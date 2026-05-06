# WWT DevOps Assessment

## Overview

This project contains deployment setup for a 3-tier application.

Application flow:
Frontend -> API -> Redis

## AWS Services Used

- VPC
- Subnets
- Security Groups
- S3
- Application Load Balancer
- Compute resources
- Redis

## Deployment Steps

Initialize terraform:
terraform init

Check execution plan:
terraform plan

Deploy resources:
terraform apply

## Security

- Restricted security group rules
- Backend access only through load balancer
- Basic least privilege approach

## Scalability

The architecture supports horizontal scaling and can be extended with autoscaling.

## Monitoring

Monitoring can be added using CloudWatch, Prometheus, or Grafana.
