\# Elevate Labs DevOps Internship – Task 3

\## Infrastructure as Code (IaC) with Terraform



\### Objective

Provision and manage a local Docker container using Terraform.



\### Tools Used

\- Terraform

\- Docker Desktop

\- Nginx

\- Windows PowerShell



\### Project Description

This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker.



Terraform was used to download the Nginx Docker image and create a container named `terraform-nginx`.



\### Configuration

\- Docker Image: nginx:latest

\- Container Name: terraform-nginx

\- Internal Port: 80

\- External Port: 8081



\### Terraform Commands Executed



1\. `terraform init` – Initialize Terraform and download the Docker provider.

2\. `terraform plan` – Preview infrastructure changes.

3\. `terraform apply` – Create the Docker image and container.

4\. `docker ps` – Verify the running container.

5\. `terraform state list` – Check Terraform-managed resources.

6\. `terraform destroy` – Remove the created infrastructure.



\### Testing

The Nginx web server was accessed successfully using:



http://localhost:8081



\### Result

Successfully provisioned a Docker container using Terraform. Verified the running container and Terraform state, then successfully destroyed the resources.



\### Learning Outcome

Learned the fundamentals of Infrastructure as Code, Terraform providers, resource provisioning, execution plans, state management, and infrastructure destruction.



\### Internship

Elevate Labs – DevOps Internship  

Task 3: Infrastructure as Code (IaC) with Terraform

Name:Lekshmi A



