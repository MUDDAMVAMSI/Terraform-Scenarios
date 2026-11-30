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

**Step 1:** Fetch the existing VPC
```hcl
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["Production-VPC"]
  }
}
```

- data "aws_vpc" – fetches an existing VPC.
- filter – applies a condition to search for the VPC.
- tag:Name – searches based on the VPC's Name tag.
- values – the name of the VPC we want to find.
  
Terraform searches AWS for the VPC whose Name tag is Production-VPC

**Step 2:** How do we get the VPC ID?
```hcl
data.aws_vpc.existing.id
```

This expression gives us the VPC ID of the VPC Terraform fetched.

For example, it might return:

vpc-0abc123456789

We don't need to manually enter that ID in our Terraform code.

**Step 3:** Fetch the subnet inside that VPC
```hcl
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
```

Here Terraform searches for a subnet with the specified Name tag and confirms that it belongs to the VPC we fetched.

**Step 4:** Pass the subnet ID to EC2
```hcl
subnet_id = data.aws_subnet.existing.id
```

This tells Terraform to launch the EC2 instance in the existing subnet that it fetched.
