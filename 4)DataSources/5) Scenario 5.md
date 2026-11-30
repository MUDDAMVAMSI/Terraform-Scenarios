# Scenario 5: Fetch an existing IAM Role

Your company has an existing IAM role for EC2 instances.
- How will you retrieve the IAM role?
- How will you attach the existing IAM instance profile to a new EC2 instance?

**Ans**:If my organization already has an IAM role for EC2, I can fetch it using the aws_iam_role data source. However, EC2 requires an IAM instance profile to attach the role. So I use the aws_iam_instance_profile data source to fetch the existing instance profile and pass its name to the EC2 resource using the iam_instance_profile argument. This allows EC2 to access AWS services based on the permissions assigned to that IAM role.
If my organization already has an IAM role for EC2, I can fetch it using the aws_iam_role data source. However, EC2 requires an IAM instance profile to attach the role. So I use the aws_iam_instance_profile data source to fetch the existing instance profile and pass its name to the EC2 resource using the iam_instance_profile argument. This allows EC2 to access AWS services based on the permissions assigned to that IAM role.

**IAM Instance Profile:** An IAM Instance Profile is a container that holds an IAM role so that an EC2 instance can use that role.
```hcl
provider "aws" {
  region = "ap-south-1"
}

# Fetch existing IAM Role
data "aws_iam_role" "existing" {
  name = "EC2-S3-Access-Role"
}

# Fetch existing IAM Instance Profile
data "aws_iam_instance_profile" "existing" {
  name = "EC2-S3-Instance-Profile"
}

# Create EC2 instance
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxxxxxx"
  instance_type = "t3.micro"

  # Attach existing IAM Instance Profile
  iam_instance_profile = data.aws_iam_instance_profile.existing.name

  tags = {
    Name = "Production-Web-Server"
  }
}
```
**Step 1: Fetch the existing IAM Role**

```hcl
data "aws_iam_role" "existing" {
  name = "EC2-S3-Access-Role"
}
```

- data "aws_iam_role" – fetches an existing IAM role.
- existing – Terraform reference name.
- name – actual IAM role name in AWS.

To retrieve the role ARN:
```hcl
data.aws_iam_role.existing.arn
```

**Step 2: Fetch the existing Instance Profile**
```hcl
data "aws_iam_instance_profile" "existing" {
  name = "EC2-S3-Instance-Profile"
}
```

This fetches the existing IAM instance profile from AWS.

To retrieve its name:
```hcl
data.aws_iam_instance_profile.existing.name
```

**Step 3: Attach it to EC2**
This is the most important line:
```hcl
iam_instance_profile = data.aws_iam_instance_profile.existing.name
```

This tells Terraform to attach the existing IAM instance profile to the newly created EC2 instance.

**What happens after attachment?**

Suppose the IAM role has permission to access S3.

Your EC2 instance can use the IAM role's permissions to access authorized S3 buckets without storing AWS access keys on the EC2 server.
