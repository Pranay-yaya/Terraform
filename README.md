# Terraform Basic Assignment (AWS)

## Objective
Learn Terraform basics including `init`, `plan`, `apply`, and creating AWS resources using Infrastructure as Code.

## Project Structure
```
terraform-assignment/
├── main.tf           # Provider and EC2 resource configuration
├── variables.tf      # Input variable declarations
├── outputs.tf        # Output values after apply
├── terraform.tfvars  # Actual variable values
└── README.md         # This file
```

## Prerequisites
- Terraform installed
- AWS CLI configured (`aws configure`)

## Resources Created
| Property      | Value                          |
|---------------|-------------------------------|
| Resource      | AWS EC2 Instance              |
| AMI           | ami-0f58b397bc5c1f2e8         |
| Instance Type | t2.micro                      |
| Region        | ap-south-1 (Mumbai)           |
| Name Tag      | Terraform-Student-Instance    |

## Commands to Run

### Step 1 — Initialize
```bash
terraform init
```

### Step 2 — Plan
```bash
terraform plan
```

### Step 3 — Apply
```bash
terraform apply
```
Type `yes` when prompted.

### Step 4 — Destroy (cleanup)
```bash
terraform destroy
```

## Outputs
After apply, Terraform will show:
- `instance_public_ip` — Public IP of the EC2 instance
- `instance_id`         — Unique instance ID
- `instance_state`      — Current state (running/stopped)
