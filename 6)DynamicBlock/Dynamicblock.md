**Why do we use dynamic blocks?**

Suppose you are creating an AWS Security Group and need to allow:
- HTTP (Port 80)
- HTTPS (Port 443)
- SSH (Port 22)
Without dynamic blocks, you manually write multiple ingress blocks. If the number of rules increases, your code becomes repetitive.

Dynamic blocks help reduce that repetition.

**Without a dynamic block**

You manually write each ingress block:

**Problem:** If you have 10 or 20 ingress rules, you have to repeat the same structure again and again.

```hcl
resource "aws_security_group" "web" {
  name = "web-sg"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]
  }
}
```


**With a dynamic block**:

Instead of writing multiple ingress blocks manually, we can use a dynamic block.

```hcl
variable "ingress_rules" {
  default = [
    {
      port = 80
      cidr = "0.0.0.0/0"
    },
    {
      port = 443
      cidr = "0.0.0.0/0"
    },
    {
      port = 22
      cidr = "10.0.0.0/16"
    }
  ]
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ingress_rules

    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = [ingress.value.cidr]
    }
  }
}
```