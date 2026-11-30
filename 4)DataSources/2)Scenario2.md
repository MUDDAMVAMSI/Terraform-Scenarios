# Scenario 2: Fetch an existing VPC
Your organization already has a VPC created manually in AWS. You need to deploy EC2 instances inside that VPC using Terraform.
- How will you fetch the existing VPC ID?
- How will you select a VPC based on its Name tag?

```hcl
provider "aws" {
  region = "ap-south-1"
}

# Fetch existing VPC using Name tag
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["Production-VPC"]
  }
}

# Fetch existing subnet inside that VPC
data "aws_subnet" "existing" {
  filter {
    name   = "tag:Name"
    values = ["Production-Public-Subnet"]
  }

  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.existing.id]
  }
}

# Create EC2 inside existing VPC's subnet
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxxxxxx"
  instance_type  = "t3.micro"
  subnet_id      = data.aws_subnet.existing.id

  tags = {
    Name = "Production-Web-Server"
  }
}
```

