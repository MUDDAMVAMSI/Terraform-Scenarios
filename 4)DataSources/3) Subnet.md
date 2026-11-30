# Scenario 3: Fetch existing subnets

You have an existing VPC with multiple public and private subnets.
- How will you fetch all private subnet IDs?
- How will you pass those subnet IDs to an Auto Scaling Group?

```hcl
provider "aws" {
  region = "ap-south-1"
}

# Fetch existing VPC
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["Production-VPC"]
  }
}

# Fetch all private subnet IDs
data "aws_subnets" "private" {

  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.existing.id]
  }

  filter {
    name   = "tag:Tier"
    values = ["Private"]
  }
}

# Launch Template
resource "aws_launch_template" "web" {
  name_prefix   = "production-web-"
  image_id      = "ami-xxxxxxxxxxxx"
  instance_type = "t3.micro"
}

# Auto Scaling Group
resource "aws_autoscaling_group" "web" {
  name = "production-web-asg"

  min_size         = 2
  max_size         = 5
  desired_capacity = 2

  # Pass all fetched private subnet IDs
  vpc_zone_identifier = data.aws_subnets.private.ids

  launch_template {
    id      = aws_launch_template.web.id
    version = "$Latest"
  }
}
```
**Step 1: Fetch the existing VPC**
```hcl
data "aws_vpc" "existing" {
  filter {
    name   = "tag:Name"
    values = ["Production-VPC"]
  }
}
```

This fetches the existing VPC using its Name tag.

**Step 2: Fetch all private subnets**

```hcl
data "aws_subnets" "private" {

  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.existing.id]
  }

  filter {
    name   = "tag:Tier"
    values = ["Private"]
  }
}
```

This fetches the existing VPC using its Name tag.

| Code | Purpose |
|---|---|
| `aws_subnets` | Fetches multiple existing subnets |
| `vpc-id` | Searches only inside the selected VPC |
| `tag:Tier` | Filters using the subnet's Tier tag |
| `Private` | Selects private subnets |

**Step 3: Pass subnet IDs to ASG**

This is the most important line:
```hcl
vpc_zone_identifier = data.aws_subnets.private.ids
```

- data – refers to a data source.
- aws_subnets – fetches multiple subnets.
- private – our Terraform reference name.
- ids – returns all matching subnet IDs.
The ASG receives both private subnet IDs and can distribute EC2 instances across the selected Availability Zones.
