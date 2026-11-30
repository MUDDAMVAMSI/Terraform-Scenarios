# Scenario 4: Fetch an existing Security Group
Your team has already created a security group manually.
- How will you retrieve its ID using Terraform?
- How will you attach that security group to a newly created EC2 instance?

```hcl
provider "aws" {
  region = "ap-south-1"
}

# Fetch existing Security Group
data "aws_security_group" "existing" {
  filter {
    name   = "group-name"
    values = ["Production-SG"]
  }
}

# Create EC2 instance
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxxxxxx"
  instance_type = "t3.micro"

  # Attach existing Security Group
  vpc_security_group_ids = [
    data.aws_security_group.existing.id
  ]

  tags = {
    Name = "Production-Web-Server"
  }
}
```
