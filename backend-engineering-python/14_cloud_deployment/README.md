# 14 — Cloud Deployment: AWS & Deployment Strategies

> Shipping code to production is where theory meets reality. Learn to do it safely, reliably, and automatically.

---

## 1. AWS Core Services for Backends

```
EC2      — Virtual machines. Run your Docker containers.
ECS/EKS  — Container orchestration. Run containers at scale.
RDS      — Managed PostgreSQL/MySQL. Automated backups, replication.
ElastiCache — Managed Redis/Memcached.
S3       — Object storage. Images, files, backups.
SQS      — Managed message queue (simpler alternative to Kafka).
Lambda   — Serverless functions. Pay per execution.
CloudFront — CDN. Serve static assets globally.
ALB      — Application Load Balancer. Distribute traffic.
Route53  — DNS management.
ECR      — Container registry (like DockerHub, but AWS).
Secrets Manager — Store API keys, DB passwords securely.
CloudWatch — Logs, metrics, alerts.
```

---

## 2. Infrastructure as Code with Terraform

```hcl
# infrastructure/main.tf

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  
  # Store state in S3 (team collaboration)
  backend "s3" {
    bucket = "myapp-terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}

provider "aws" {
  region = var.aws_region
}

# ── VPC (Virtual Private Cloud) ────────────────────────
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.0"
  
  name = "${var.app_name}-vpc"
  cidr = "10.0.0.0/16"
  
  azs             = ["us-east-1a", "us-east-1b", "us-east-1c"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]
  
  enable_nat_gateway = true  # Private subnets can reach internet
  single_nat_gateway = false # HA: one NAT per AZ
}

# ── RDS PostgreSQL ─────────────────────────────────────
resource "aws_db_instance" "postgres" {
  identifier        = "${var.app_name}-db"
  engine            = "postgres"
  engine_version    = "15.4"
  instance_class    = "db.t3.medium"
  allocated_storage = 100
  storage_encrypted = true
  
  db_name  = var.db_name
  username = var.db_username
  password = var.db_password  # Use AWS Secrets Manager in production
  
  multi_az               = true  # HA: standby in another AZ
  backup_retention_period = 7    # 7 days of automated backups
  deletion_protection    = true  # Prevent accidental deletion
  
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.db.id]
  
  tags = local.common_tags
}

# ── ElastiCache Redis ──────────────────────────────────
resource "aws_elasticache_replication_group" "redis" {
  replication_group_id = "${var.app_name}-redis"
  description          = "Redis cluster for ${var.app_name}"
  
  node_type            = "cache.t3.medium"
  num_cache_clusters   = 2  # Primary + 1 replica
  parameter_group_name = "default.redis7"
  port                 = 6379
  
  automatic_failover_enabled = true
  at_rest_encryption_enabled = true
  transit_encryption_enabled = true
  
  subnet_group_name    = aws_elasticache_subnet_group.main.name
  security_group_ids   = [aws_security_group.redis.id]
}

# ── ECS Cluster ────────────────────────────────────────
resource "aws_ecs_cluster" "main" {
  name = "${var.app_name}-cluster"
  
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

# ── ECS Task Definition ────────────────────────────────
resource "aws_ecs_task_definition" "api" {
  family                   = "${var.app_name}-api"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "512"
  memory                   = "1024"
  execution_role_arn       = aws_iam_role.ecs_execution.arn
  task_role_arn            = aws_iam_role.ecs_task.arn
  
  container_definitions = jsonencode([{
    name  = "api"
    image = "${var.ecr_repo}:${var.image_tag}"
    
    portMappings = [{
      containerPort = 8000
      protocol      = "tcp"
    }]
    
    environment = [
      { name = "DEBUG", value = "false" },
      { name = "WORKERS", value = "4" }
    ]
    
    secrets = [
      {
        name      = "DATABASE_URL"
        valueFrom = aws_secretsmanager_secret.db_url.arn
      },
      {
        name      = "SECRET_KEY"
        valueFrom = aws_secretsmanager_secret.secret_key.arn
      }
    ]
    
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = "/ecs/${var.app_name}"
        "awslogs-region"        = var.aws_region
        "awslogs-stream-prefix" = "api"
      }
    }
    
    healthCheck = {
      command     = ["CMD-SHELL", "curl -f http://localhost:8000/health || exit 1"]
      interval    = 30
      timeout     = 10
      retries     = 3
      startPeriod = 60
    }
  }])
}

# ── ECS Service with Auto Scaling ──────────────────────
resource "aws_ecs_service" "api" {
  name            = "${var.app_name}-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = 2
  launch_type     = "FARGATE"
  
  network_configuration {
    subnets          = module.vpc.private_subnets
    security_groups  = [aws_security_group.api.id]
    assign_public_ip = false
  }
  
  load_balancer {
    target_group_arn = aws_lb_target_group.api.arn
    container_name   = "api"
    container_port   = 8000
  }
  
  deployment_configuration {
    maximum_percent         = 200  # Allow 200% during deployment
    minimum_healthy_percent = 100  # Never go below 100%
  }
  
  deployment_circuit_breaker {
    enable   = true   # Auto-rollback on deployment failure
    rollback = true
  }
}

# Auto Scaling
resource "aws_appautoscaling_policy" "api_cpu" {
  name               = "${var.app_name}-api-cpu"
  policy_type        = "TargetTrackingScaling"
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.api.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
  
  target_tracking_scaling_policy_configuration {
    target_value = 70  # Scale when CPU > 70%
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    scale_in_cooldown  = 300  # Wait 5 min before scaling in
    scale_out_cooldown = 60   # Scale out quickly
  }
}
```

---

## 3. CI/CD Pipeline with GitHub Actions

```yaml
# .github/workflows/deploy.yml

name: Build, Test, and Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: myapp-api
  ECS_CLUSTER: myapp-cluster
  ECS_SERVICE: myapp-api

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_DB: testdb
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
          cache: 'pip'
      
      - name: Install dependencies
        run: pip install -r requirements.txt -r requirements-dev.txt
      
      - name: Run linting
        run: |
          ruff check .
          mypy .
      
      - name: Run tests
        run: pytest tests/ -v --cov=app --cov-report=xml
        env:
          DATABASE_URL: postgresql://postgres:test@localhost/testdb
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3

  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}
      
      - name: Login to ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2
      
      - name: Build, tag, and push Docker image
        id: build-image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:latest .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
          echo "image=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" >> $GITHUB_OUTPUT
      
      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster $ECS_CLUSTER \
            --service $ECS_SERVICE \
            --force-new-deployment \
            --region $AWS_REGION
          
          # Wait for deployment to complete
          aws ecs wait services-stable \
            --cluster $ECS_CLUSTER \
            --services $ECS_SERVICE
          
          echo "✅ Deployment successful!"
```

---

## 4. Deployment Strategies

```python
"""
1. Rolling Deployment (default ECS behavior):
   - Replace old instances one by one
   - No downtime
   - Brief period of mixed versions
   - Simple, good for most cases

2. Blue-Green Deployment:
   - Run TWO identical environments (Blue=current, Green=new)
   - Deploy to Green, test, switch traffic
   - Instant switch, zero downtime, easy rollback
   - 2x infrastructure cost during deployment

3. Canary Deployment:
   - Route 5% of traffic to new version
   - Monitor error rates and latency
   - Gradually increase to 100% if healthy
   - Best for: high-risk changes, critical services

4. Feature Flags:
   - Deploy code but enable features per user/group
   - Roll out to 1% → 10% → 100%
   - Disable without redeployment
   - Services: LaunchDarkly, Flagsmith
"""
```

---

## 📝 Production Readiness Checklist

```
Infrastructure:
  ✅ Load balancer with health checks
  ✅ Auto-scaling (scale up AND down)
  ✅ Multi-AZ database (no single point of failure)
  ✅ Database backups (automated + tested)
  ✅ Redis HA (replication group)

Security:
  ✅ Secrets in AWS Secrets Manager (not env files)
  ✅ VPC with private subnets (DB not publicly accessible)
  ✅ Security groups (minimal open ports)
  ✅ SSL/TLS everywhere
  ✅ WAF (Web Application Firewall)

Observability:
  ✅ Structured logging (JSON) to CloudWatch
  ✅ Metrics dashboard (CPU, memory, error rate, latency)
  ✅ Alerts (PagerDuty/SNS for P1 issues)
  ✅ Distributed tracing (AWS X-Ray or Jaeger)

Operations:
  ✅ CI/CD pipeline (automated deploys, no manual steps)
  ✅ Rollback procedure (< 5 minutes)
  ✅ Runbook for common incidents
  ✅ Load testing before go-live
```

---

🎉 **You've completed all 14 chapters!**

→ Now build the [Projects →](../projects/README.md)
