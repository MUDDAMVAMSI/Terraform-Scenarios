# 1.You need to create an EC2 instance in an existing VPC using the latest Amazon Linux AMI. You don't want to hardcode the AMI ID, VPC ID, or subnet ID. How will you achieve this?
```hcl
# Fetch latest AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

# Fetch existing VPC
data "aws_vpc" "existing" {
  tags = {
    Name = "Production-VPC"
  }
}

# Fetch existing subnet
data "aws_subnet" "existing" {
  vpc_id = data.aws_vpc.existing.id

  tags = {
    Name = "Production-Private-Subnet"
  }
}

# Create EC2 instance
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  subnet_id     = data.aws_subnet.existing.id

  tags = {
    Name = "Production-Web-Server"
  }
}
```

# 2. Network team created VPC. You are creating EC2. How will you use their VPC?


```hcl
provider "aws" {
  region = "ap-south-1"
}

# Fetch existing VPC created by Network team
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
    values = ["Production-Private-Subnet"]
  }

  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.existing.id]
  }
}

# Create EC2 inside their VPC
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxxxxxx"
  instance_type  = "t3.micro"

  subnet_id = data.aws_subnet.existing.id

  tags = {
    Name = "My-EC2"
  }
}
```
