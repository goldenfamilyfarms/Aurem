# AWS Deployment Guide for Aurem

## Overview

This guide provides comprehensive instructions for deploying applications to AWS. Since the Aurem codebase is currently minimal, this guide covers multiple deployment strategies that can be applied based on your application type.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Deployment Options](#deployment-options)
3. [Option 1: Container Deployment (ECS/Fargate)](#option-1-container-deployment-ecsfargate)
4. [Option 2: Elastic Beanstalk](#option-2-elastic-beanstalk)
5. [Option 3: EC2 with Auto Scaling](#option-3-ec2-with-auto-scaling)
6. [Option 4: Serverless (Lambda + API Gateway)](#option-4-serverless-lambda--api-gateway)
7. [Option 5: Kubernetes (EKS)](#option-5-kubernetes-eks)
8. [Database Setup](#database-setup)
9. [CI/CD Pipeline](#cicd-pipeline)
10. [Security Best Practices](#security-best-practices)
11. [Monitoring and Logging](#monitoring-and-logging)
12. [Cost Optimization](#cost-optimization)

---

## Prerequisites

### Required Tools

```bash
# AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Configure AWS credentials
aws configure
```

### AWS Account Setup

1. **Create AWS Account**: Sign up at [aws.amazon.com](https://aws.amazon.com)
2. **Set up IAM User**:
   - Navigate to IAM Console
   - Create new user with programmatic access
   - Attach policies: `AdministratorAccess` (dev) or create custom policies (production)
   - Save Access Key ID and Secret Access Key

3. **Configure AWS CLI**:
```bash
aws configure
# AWS Access Key ID: [your-access-key]
# AWS Secret Access Key: [your-secret-key]
# Default region name: us-east-1
# Default output format: json
```

---

## Deployment Options

### Decision Matrix

| Deployment Type | Best For | Complexity | Cost | Scalability |
|----------------|----------|------------|------|-------------|
| ECS/Fargate | Containerized apps | Medium | Medium | High |
| Elastic Beanstalk | Quick deployments | Low | Low-Medium | Medium |
| EC2 | Full control needed | High | Variable | High |
| Lambda | Event-driven/APIs | Low | Low | Very High |
| EKS | Complex microservices | Very High | High | Very High |

---

## Option 1: Container Deployment (ECS/Fargate)

**Recommended for**: Containerized applications requiring scalability without managing servers.

### Step 1: Create Dockerfile

```dockerfile
# Example Dockerfile (Node.js application)
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["node", "index.js"]
```

### Step 2: Build and Push to ECR

```bash
# Create ECR repository
aws ecr create-repository --repository-name aurem --region us-east-1

# Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

# Build image
docker build -t aurem .

# Tag image
docker tag aurem:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/aurem:latest

# Push to ECR
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/aurem:latest
```

### Step 3: Create ECS Cluster

```bash
# Create cluster
aws ecs create-cluster --cluster-name aurem-cluster --region us-east-1

# Or use Fargate (serverless)
aws ecs create-cluster \
  --cluster-name aurem-fargate-cluster \
  --capacity-providers FARGATE FARGATE_SPOT \
  --region us-east-1
```

### Step 4: Create Task Definition

Create `task-definition.json`:

```json
{
  "family": "aurem-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "containerDefinitions": [
    {
      "name": "aurem-container",
      "image": "<account-id>.dkr.ecr.us-east-1.amazonaws.com/aurem:latest",
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {
          "name": "NODE_ENV",
          "value": "production"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/aurem",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

Register the task:
```bash
aws ecs register-task-definition --cli-input-json file://task-definition.json
```

### Step 5: Create Load Balancer

```bash
# Create Application Load Balancer
aws elbv2 create-load-balancer \
  --name aurem-alb \
  --subnets subnet-12345678 subnet-87654321 \
  --security-groups sg-12345678 \
  --scheme internet-facing \
  --type application

# Create target group
aws elbv2 create-target-group \
  --name aurem-targets \
  --protocol HTTP \
  --port 3000 \
  --vpc-id vpc-12345678 \
  --target-type ip \
  --health-check-path /health

# Create listener
aws elbv2 create-listener \
  --load-balancer-arn <alb-arn> \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=<target-group-arn>
```

### Step 6: Create ECS Service

```bash
aws ecs create-service \
  --cluster aurem-fargate-cluster \
  --service-name aurem-service \
  --task-definition aurem-task \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-12345678,subnet-87654321],securityGroups=[sg-12345678],assignPublicIp=ENABLED}" \
  --load-balancers targetGroupArn=<target-group-arn>,containerName=aurem-container,containerPort=3000
```

---

## Option 2: Elastic Beanstalk

**Recommended for**: Quick deployments with minimal configuration.

### Step 1: Install EB CLI

```bash
pip install awsebcli
```

### Step 2: Initialize Elastic Beanstalk

```bash
# Initialize in your project directory
eb init

# Follow prompts:
# - Select region
# - Select application name: aurem
# - Select platform (Node.js, Python, Docker, etc.)
# - Choose to use CodeCommit (optional)
```

### Step 3: Create Environment and Deploy

```bash
# Create environment
eb create aurem-prod-env \
  --instance-type t3.medium \
  --envvars NODE_ENV=production,PORT=8080

# Deploy application
eb deploy

# Open application in browser
eb open
```

### Step 4: Configure Environment

Create `.ebextensions/01_environment.config`:

```yaml
option_settings:
  aws:elasticbeanstalk:application:environment:
    NODE_ENV: production
    PORT: 8080
  aws:autoscaling:launchconfiguration:
    InstanceType: t3.medium
  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 4
  aws:elasticbeanstalk:environment:
    EnvironmentType: LoadBalanced
    LoadBalancerType: application
```

### Step 5: Set up Auto Scaling

```bash
# Configure scaling
eb config

# Or create .ebextensions/02_autoscaling.config:
```

```yaml
option_settings:
  aws:autoscaling:trigger:
    MeasureName: CPUUtilization
    Unit: Percent
    UpperThreshold: 70
    LowerThreshold: 20
    UpperBreachScaleIncrement: 1
    LowerBreachScaleIncrement: -1
```

---

## Option 3: EC2 with Auto Scaling

**Recommended for**: Applications requiring full OS control.

### Step 1: Create Launch Template

```bash
# Create launch template
aws ec2 create-launch-template \
  --launch-template-name aurem-launch-template \
  --version-description "Version 1" \
  --launch-template-data '{
    "ImageId": "ami-0c55b159cbfafe1f0",
    "InstanceType": "t3.medium",
    "KeyName": "your-key-pair",
    "SecurityGroupIds": ["sg-12345678"],
    "UserData": "IyEvYmluL2Jhc2gKc3VkbyB5dW0gdXBkYXRlIC15CnN1ZG8geXVtIGluc3RhbGwgLXkgZG9ja2VyCnN1ZG8gc2VydmljZSBkb2NrZXIgc3RhcnQKc3VkbyB1c2VybW9kIC1hIC1HIGRvY2tlciBlYzItdXNlcg==",
    "IamInstanceProfile": {
      "Arn": "arn:aws:iam::123456789012:instance-profile/EC2-Role"
    },
    "TagSpecifications": [{
      "ResourceType": "instance",
      "Tags": [{"Key": "Name", "Value": "Aurem-Instance"}]
    }]
  }'
```

### Step 2: Create Auto Scaling Group

```bash
# Create Auto Scaling Group
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name aurem-asg \
  --launch-template LaunchTemplateName=aurem-launch-template \
  --min-size 2 \
  --max-size 6 \
  --desired-capacity 2 \
  --vpc-zone-identifier "subnet-12345678,subnet-87654321" \
  --target-group-arns <target-group-arn> \
  --health-check-type ELB \
  --health-check-grace-period 300
```

### Step 3: Configure Scaling Policies

```bash
# CPU-based scaling
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name aurem-asg \
  --policy-name cpu-scale-up \
  --scaling-adjustment 1 \
  --adjustment-type ChangeInCapacity \
  --cooldown 300

# Create CloudWatch alarm
aws cloudwatch put-metric-alarm \
  --alarm-name cpu-high \
  --alarm-description "Scale up when CPU > 70%" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 70 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --alarm-actions <scaling-policy-arn>
```

### Step 4: User Data Script for Application Deployment

Create `user-data.sh`:

```bash
#!/bin/bash

# Update system
yum update -y

# Install Docker
yum install -y docker
service docker start
usermod -a -G docker ec2-user

# Install Docker Compose
curl -L "https://github.com/docker/compose/releases/download/v2.20.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# Pull and run application
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
docker pull <account-id>.dkr.ecr.us-east-1.amazonaws.com/aurem:latest
docker run -d -p 80:3000 --name aurem <account-id>.dkr.ecr.us-east-1.amazonaws.com/aurem:latest

# Install CloudWatch agent
wget https://s3.amazonaws.com/amazoncloudwatch-agent/amazon_linux/amd64/latest/amazon-cloudwatch-agent.rpm
rpm -U ./amazon-cloudwatch-agent.rpm
```

---

## Option 4: Serverless (Lambda + API Gateway)

**Recommended for**: Event-driven applications, APIs, microservices.

### Step 1: Install Serverless Framework

```bash
npm install -g serverless
```

### Step 2: Create Serverless Configuration

Create `serverless.yml`:

```yaml
service: aurem

provider:
  name: aws
  runtime: nodejs18.x
  region: us-east-1
  stage: ${opt:stage, 'dev'}
  memorySize: 256
  timeout: 30
  environment:
    NODE_ENV: production
    STAGE: ${self:provider.stage}
  iam:
    role:
      statements:
        - Effect: Allow
          Action:
            - dynamodb:Query
            - dynamodb:Scan
            - dynamodb:GetItem
            - dynamodb:PutItem
          Resource: "arn:aws:dynamodb:${self:provider.region}:*:table/*"

functions:
  api:
    handler: src/handler.main
    events:
      - http:
          path: /{proxy+}
          method: ANY
          cors: true
      - http:
          path: /
          method: ANY
          cors: true

  scheduled:
    handler: src/cron.handler
    events:
      - schedule: rate(1 hour)

plugins:
  - serverless-offline
  - serverless-domain-manager

custom:
  customDomain:
    domainName: api.aurem.com
    certificateName: '*.aurem.com'
    basePath: ''
    stage: ${self:provider.stage}
    createRoute53Record: true
```

### Step 3: Create Lambda Handler

Create `src/handler.js`:

```javascript
'use strict';

module.exports.main = async (event) => {
  return {
    statusCode: 200,
    headers: {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Credentials': true,
    },
    body: JSON.stringify({
      message: 'Aurem API',
      input: event,
    }),
  };
};
```

### Step 4: Deploy

```bash
# Deploy to AWS
serverless deploy --stage prod

# Deploy single function
serverless deploy function -f api --stage prod

# View logs
serverless logs -f api --tail
```

### Step 5: Using SAM (AWS Serverless Application Model)

Create `template.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: Aurem Serverless Application

Globals:
  Function:
    Timeout: 30
    Runtime: nodejs18.x
    Environment:
      Variables:
        ENVIRONMENT: production

Resources:
  AuremFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.handler
      Events:
        ApiEvent:
          Type: Api
          Properties:
            Path: /{proxy+}
            Method: ANY
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref AuremTable

  AuremTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: aurem-table
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: id
          AttributeType: S
      KeySchema:
        - AttributeName: id
          KeyType: HASH

Outputs:
  ApiUrl:
    Description: "API Gateway endpoint URL"
    Value: !Sub "https://${ServerlessRestApi}.execute-api.${AWS::Region}.amazonaws.com/Prod/"
```

Deploy with SAM:
```bash
sam build
sam deploy --guided
```

---

## Option 5: Kubernetes (EKS)

**Recommended for**: Complex microservices architectures.

### Step 1: Install Tools

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Install eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
```

### Step 2: Create EKS Cluster

```bash
# Create cluster (takes ~15 minutes)
eksctl create cluster \
  --name aurem-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 4 \
  --managed

# Update kubeconfig
aws eks update-kubeconfig --name aurem-cluster --region us-east-1
```

### Step 3: Create Kubernetes Manifests

Create `k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: aurem-deployment
  labels:
    app: aurem
spec:
  replicas: 3
  selector:
    matchLabels:
      app: aurem
  template:
    metadata:
      labels:
        app: aurem
    spec:
      containers:
      - name: aurem
        image: <account-id>.dkr.ecr.us-east-1.amazonaws.com/aurem:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: "production"
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: aurem-service
spec:
  selector:
    app: aurem
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: LoadBalancer
```

Create `k8s/hpa.yaml` (Horizontal Pod Autoscaler):

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: aurem-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: aurem-deployment
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

### Step 4: Deploy to EKS

```bash
# Apply manifests
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/hpa.yaml

# Check deployment
kubectl get pods
kubectl get services
kubectl get hpa

# Get load balancer URL
kubectl get service aurem-service -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

### Step 5: Set up Ingress Controller

```bash
# Install AWS Load Balancer Controller
curl -o iam-policy.json https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/install/iam_policy.json

aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam-policy.json

eksctl create iamserviceaccount \
  --cluster=aurem-cluster \
  --namespace=kube-system \
  --name=aws-load-balancer-controller \
  --attach-policy-arn=arn:aws:iam::<account-id>:policy/AWSLoadBalancerControllerIAMPolicy \
  --override-existing-serviceaccounts \
  --approve

# Install controller using Helm
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=aurem-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

---

## Database Setup

### RDS (Relational Database)

```bash
# Create PostgreSQL database
aws rds create-db-instance \
  --db-instance-identifier aurem-db \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password <your-password> \
  --allocated-storage 20 \
  --vpc-security-group-ids sg-12345678 \
  --db-subnet-group-name aurem-db-subnet-group \
  --backup-retention-period 7 \
  --preferred-backup-window "03:00-04:00" \
  --preferred-maintenance-window "mon:04:00-mon:05:00" \
  --storage-encrypted \
  --multi-az
```

### DynamoDB (NoSQL)

```bash
# Create DynamoDB table
aws dynamodb create-table \
  --table-name aurem-data \
  --attribute-definitions \
    AttributeName=id,AttributeType=S \
    AttributeName=timestamp,AttributeType=N \
  --key-schema \
    AttributeName=id,KeyType=HASH \
    AttributeName=timestamp,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --tags Key=Environment,Value=Production
```

### ElastiCache (Redis)

```bash
# Create Redis cluster
aws elasticache create-cache-cluster \
  --cache-cluster-id aurem-redis \
  --cache-node-type cache.t3.micro \
  --engine redis \
  --num-cache-nodes 1 \
  --cache-subnet-group-name aurem-cache-subnet \
  --security-group-ids sg-12345678
```

---

## CI/CD Pipeline

### GitHub Actions

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to AWS

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: aurem
  ECS_SERVICE: aurem-service
  ECS_CLUSTER: aurem-cluster
  ECS_TASK_DEFINITION: task-definition.json
  CONTAINER_NAME: aurem-container

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Run linter
        run: npm run lint

  build-and-deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1

      - name: Build, tag, and push image to Amazon ECR
        id: build-image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest
          echo "image=$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG" >> $GITHUB_OUTPUT

      - name: Fill in the new image ID in the Amazon ECS task definition
        id: task-def
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: ${{ env.ECS_TASK_DEFINITION }}
          container-name: ${{ env.CONTAINER_NAME }}
          image: ${{ steps.build-image.outputs.image }}

      - name: Deploy Amazon ECS task definition
        uses: aws-actions/amazon-ecs-deploy-task-definition@v1
        with:
          task-definition: ${{ steps.task-def.outputs.task-definition }}
          service: ${{ env.ECS_SERVICE }}
          cluster: ${{ env.ECS_CLUSTER }}
          wait-for-service-stability: true

      - name: Notify deployment
        run: |
          echo "Deployment complete!"
          echo "Image: ${{ steps.build-image.outputs.image }}"
```

### AWS CodePipeline

Create `buildspec.yml` for CodeBuild:

```yaml
version: 0.2

phases:
  pre_build:
    commands:
      - echo Logging in to Amazon ECR...
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com
      - REPOSITORY_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/$IMAGE_REPO_NAME
      - COMMIT_HASH=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
      - IMAGE_TAG=${COMMIT_HASH:=latest}
  build:
    commands:
      - echo Build started on `date`
      - echo Building the Docker image...
      - docker build -t $REPOSITORY_URI:latest .
      - docker tag $REPOSITORY_URI:latest $REPOSITORY_URI:$IMAGE_TAG
  post_build:
    commands:
      - echo Build completed on `date`
      - echo Pushing the Docker images...
      - docker push $REPOSITORY_URI:latest
      - docker push $REPOSITORY_URI:$IMAGE_TAG
      - echo Writing image definitions file...
      - printf '[{"name":"%s","imageUri":"%s"}]' $CONTAINER_NAME $REPOSITORY_URI:$IMAGE_TAG > imagedefinitions.json

artifacts:
  files: imagedefinitions.json
```

---

## Security Best Practices

### 1. IAM Roles and Policies

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:log-group:/aws/ecs/*"
    }
  ]
}
```

### 2. Secrets Management

```bash
# Store secrets in AWS Secrets Manager
aws secretsmanager create-secret \
  --name aurem/prod/database \
  --secret-string '{"username":"admin","password":"secure-password","host":"db.example.com","port":"5432"}'

# Or use AWS Systems Manager Parameter Store
aws ssm put-parameter \
  --name "/aurem/prod/api-key" \
  --value "your-api-key" \
  --type "SecureString" \
  --key-id "alias/aws/ssm"
```

### 3. VPC Security Groups

```bash
# Create security group for application
aws ec2 create-security-group \
  --group-name aurem-app-sg \
  --description "Security group for Aurem application" \
  --vpc-id vpc-12345678

# Allow HTTP from ALB
aws ec2 authorize-security-group-ingress \
  --group-id sg-app123 \
  --protocol tcp \
  --port 3000 \
  --source-group sg-alb456

# Create security group for database
aws ec2 create-security-group \
  --group-name aurem-db-sg \
  --description "Security group for Aurem database" \
  --vpc-id vpc-12345678

# Allow PostgreSQL from application
aws ec2 authorize-security-group-ingress \
  --group-id sg-db789 \
  --protocol tcp \
  --port 5432 \
  --source-group sg-app123
```

### 4. SSL/TLS Certificate

```bash
# Request certificate from ACM
aws acm request-certificate \
  --domain-name aurem.com \
  --subject-alternative-names *.aurem.com \
  --validation-method DNS

# Or upload existing certificate
aws acm import-certificate \
  --certificate fileb://certificate.pem \
  --certificate-chain fileb://certificate-chain.pem \
  --private-key fileb://private-key.pem
```

### 5. WAF (Web Application Firewall)

```bash
# Create WAF Web ACL
aws wafv2 create-web-acl \
  --name aurem-waf \
  --scope REGIONAL \
  --default-action Allow={} \
  --region us-east-1 \
  --rules file://waf-rules.json
```

---

## Monitoring and Logging

### CloudWatch Logs

```bash
# Create log group
aws logs create-log-group --log-group-name /aws/aurem/application

# Set retention policy
aws logs put-retention-policy \
  --log-group-name /aws/aurem/application \
  --retention-in-days 30
```

### CloudWatch Alarms

```bash
# CPU utilization alarm
aws cloudwatch put-metric-alarm \
  --alarm-name aurem-high-cpu \
  --alarm-description "Alert when CPU exceeds 80%" \
  --metric-name CPUUtilization \
  --namespace AWS/ECS \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --dimensions Name=ServiceName,Value=aurem-service

# Application error alarm
aws cloudwatch put-metric-alarm \
  --alarm-name aurem-high-errors \
  --alarm-description "Alert on high error rate" \
  --metric-name Errors \
  --namespace AWS/ApplicationELB \
  --statistic Sum \
  --period 60 \
  --threshold 10 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2
```

### X-Ray (Distributed Tracing)

Add to Dockerfile:
```dockerfile
# Install X-Ray daemon
RUN curl https://s3.dualstack.us-east-1.amazonaws.com/aws-xray-assets.us-east-1/xray-daemon/aws-xray-daemon-3.x.deb -o /tmp/xray.deb && \
    dpkg -i /tmp/xray.deb
```

Enable in application code (Node.js example):
```javascript
const AWSXRay = require('aws-xray-sdk-core');
const AWS = AWSXRay.captureAWS(require('aws-sdk'));
const http = AWSXRay.captureHTTPs(require('http'));
```

---

## Cost Optimization

### 1. Right-Sizing

```bash
# Use AWS Compute Optimizer
aws compute-optimizer get-ec2-instance-recommendations \
  --region us-east-1

# Review ECS service metrics
aws ecs describe-services \
  --cluster aurem-cluster \
  --services aurem-service
```

### 2. Auto Scaling

- Configure target tracking scaling policies
- Use scheduled scaling for predictable traffic patterns
- Enable scale-in protection for critical instances

### 3. Reserved Instances / Savings Plans

```bash
# Purchase Reserved Instance
aws ec2 purchase-reserved-instances-offering \
  --reserved-instances-offering-id <offering-id> \
  --instance-count 2

# Or use Savings Plans for better flexibility
# Navigate to AWS Cost Management Console
```

### 4. S3 Lifecycle Policies

```bash
# Create lifecycle policy
aws s3api put-bucket-lifecycle-configuration \
  --bucket aurem-assets \
  --lifecycle-configuration file://lifecycle.json
```

`lifecycle.json`:
```json
{
  "Rules": [
    {
      "Id": "Move to IA after 30 days",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 30,
          "StorageClass": "STANDARD_IA"
        },
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ],
      "NoncurrentVersionTransitions": [
        {
          "NoncurrentDays": 30,
          "StorageClass": "STANDARD_IA"
        }
      ]
    }
  ]
}
```

### 5. CloudWatch Cost Monitoring

```bash
# Create budget
aws budgets create-budget \
  --account-id <account-id> \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

---

## Infrastructure as Code

### Terraform Example

Create `main.tf`:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "aurem-vpc"
  }
}

# ECS Cluster
resource "aws_ecs_cluster" "main" {
  name = "aurem-cluster"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

# ECR Repository
resource "aws_ecr_repository" "app" {
  name                 = "aurem"
  image_tag_mutability = "MUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }
}

# Application Load Balancer
resource "aws_lb" "main" {
  name               = "aurem-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id

  enable_deletion_protection = true

  tags = {
    Name = "aurem-alb"
  }
}

# RDS Instance
resource "aws_db_instance" "main" {
  identifier           = "aurem-db"
  allocated_storage    = 20
  storage_type         = "gp3"
  engine               = "postgres"
  engine_version       = "15.3"
  instance_class       = "db.t3.micro"
  db_name              = "aurem"
  username             = var.db_username
  password             = var.db_password
  parameter_group_name = "default.postgres15"
  skip_final_snapshot  = false

  vpc_security_group_ids = [aws_security_group.rds.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
}

# Variables
variable "aws_region" {
  description = "AWS region"
  default     = "us-east-1"
}

variable "db_username" {
  description = "Database username"
  sensitive   = true
}

variable "db_password" {
  description = "Database password"
  sensitive   = true
}
```

Deploy with Terraform:
```bash
terraform init
terraform plan
terraform apply
```

---

## Quick Start Checklist

- [ ] Choose deployment strategy based on your application type
- [ ] Set up AWS account and IAM user
- [ ] Configure AWS CLI with credentials
- [ ] Create VPC and subnets (if needed)
- [ ] Set up security groups and network ACLs
- [ ] Create ECR repository (for containers)
- [ ] Build and push Docker image
- [ ] Set up database (RDS, DynamoDB, etc.)
- [ ] Configure secrets in Secrets Manager
- [ ] Deploy application using chosen method
- [ ] Set up load balancer and target groups
- [ ] Configure auto scaling
- [ ] Set up CloudWatch monitoring and alarms
- [ ] Configure CI/CD pipeline
- [ ] Set up domain and SSL certificate
- [ ] Configure WAF (optional)
- [ ] Implement backup strategy
- [ ] Document deployment process
- [ ] Test disaster recovery procedures

---

## Common Issues and Troubleshooting

### Issue: Container fails to start

**Solution:**
```bash
# Check ECS task logs
aws logs tail /ecs/aurem --follow

# Describe task to see stopped reason
aws ecs describe-tasks \
  --cluster aurem-cluster \
  --tasks <task-arn>
```

### Issue: Application can't connect to database

**Solution:**
- Verify security group rules allow traffic
- Check VPC and subnet configuration
- Verify database endpoint and credentials
- Test connection from within VPC

```bash
# Test from EC2/ECS task
nc -zv database-endpoint.rds.amazonaws.com 5432
```

### Issue: High costs

**Solution:**
- Review AWS Cost Explorer
- Check for unused resources
- Implement auto-scaling
- Use Spot instances where appropriate
- Set up billing alarms

---

## Additional Resources

- [AWS Documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [ECS Best Practices](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/intro.html)
- [AWS Security Best Practices](https://docs.aws.amazon.com/security/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

---

## Support

For issues specific to Aurem deployment, please refer to the main repository documentation or contact the development team.

For AWS-specific issues, consult [AWS Support](https://aws.amazon.com/support/) or [AWS Forums](https://forums.aws.amazon.com/).
