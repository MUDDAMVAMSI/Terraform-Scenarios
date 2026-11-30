# Scenario 1: Fetch an existing AMI

**You already have an AWS EC2 AMI available in your account. You want to create a new EC2 instance using the latest Amazon Linux AMI without hardcoding the AMI ID.**

```hcl
provider "aws" {
  region = "ap-south-1"
}

# Fetch the latest Amazon Linux 2023 AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-2023.*-x86_64"]
  }

  filter {
    name   = "architecture"
    values = ["x86_64"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Create EC2 using the fetched AMI ID
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type  = "t3.micro"

  tags = {
    Name = "Terraform-AMI-DataSource"
  }
}
```

**How does this code work?**

**Step 1:** Fetch the AMI

```hcl
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]
```
- data "aws_ami" – tells Terraform to search for an existing AMI.
- most_recent = true – selects the latest matching AMI.
- owners = ["amazon"] – ensures that the AMI is published by Amazon.


**Step 2:** Apply filters

```hcl
filter {
  name   = "name"
  values = ["al2023-ami-2023.*-x86_64"]
}
```
This is the important part.

It searches for AMIs whose names match the Amazon Linux 2023 naming pattern.

Other filters ensure that the AMI matches the required architecture and virtualization type.

**Step 3:** Pass the AMI ID to EC2

```hcl
resource "aws_instance" "web" {
  ami          = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
}
```

This is how we reference the AMI ID fetched by the data source.


**When you run terraform apply:**

1. Terraform connects to AWS.
2. Terraform searches for Amazon Linux 2023 AMIs using the filters.
3. It selects the latest matching AMI.
4. It retrieves the AMI ID.
5. It passes that AMI ID to the EC2 resource.
6. A new EC2 instance is launched using that AMI.
