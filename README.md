# IT-Tools on Amazon ECS Fargate

A container deployment project that runs IT-Tools on Amazon ECS using AWS Fargate.

## Architecture

Browser → Public IP → Security Group → ECS Fargate Task → IT-Tools Container

The container image is stored in Amazon ECR, and application logs are sent to Amazon CloudWatch Logs.

## AWS Services

- Amazon ECS
- AWS Fargate
- Amazon ECR
- Amazon CloudWatch Logs
- AWS IAM
- Amazon VPC
- Amazon EC2 Security Groups

## Deployment

- ECS cluster: `it-tools-cluster`
- ECS service: `it-tools-service`
- Task definition: `it-tools-task`
- Container port: `80`
- Fargate resources: `0.25 vCPU` and `512 MB`
- CloudWatch log group: `/ecs/it-tools`

## Screenshots

### Local Docker Deployment

![IT-Tools running locally](docs/screenshots/it-tools-local.png)

### ECS Fargate Deployment

![IT-Tools running on ECS Fargate](docs/screenshots/it-tools-ecs-live.png)

## Cost Control

The ECS service is scaled to zero when it is not being demonstrated.

Start the service:

```bash
aws ecs update-service \
  --cluster it-tools-cluster \
  --service it-tools-service \
  --desired-count 1 \
  --region eu-west-2
```

Stop the service:

```bash
aws ecs update-service \
  --cluster it-tools-cluster \
  --service it-tools-service \
  --desired-count 0 \
  --region eu-west-2
```

## Project Status

Initial ECS Fargate deployment completed.

### Planned Improvements

- Application Load Balancer
- Two running tasks across multiple Availability Zones
- Load balancer health checks
- Improved CloudWatch monitoring
- Infrastructure as Code
