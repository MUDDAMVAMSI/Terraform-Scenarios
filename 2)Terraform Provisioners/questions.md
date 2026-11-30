# Why are Provisioners not recommended?

Terraform documentation recommends using provisioners only as a last resort.

Why?
1. Terraform cannot fully track or manage the changes made inside the server by provisioner commands.
2. If a script fails, Terraform may mark the resource as tainted (requiring replacement) after a creation-time provisioner failure.
3. Provisioners can make deployments difficult to troubleshoot and reproduce.
4. SSH connectivity and credentials introduce additional complexity.

# Null_resource:
Scenario: You have created an EC2 instance using Terraform. After creating it, you want to execute a shell script on your local Terraform machine to:
1. Update a deployment inventory file.
2. Run a custom validation script.
3. Send a notification that the EC2 instance was created.
   
Terraform doesn't have a normal AWS resource for these actions.

This is where null_resource can help.

It acts as a placeholder resource that lets Terraform manage the execution and lifecycle of an action.
```hcl

resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "Web-Server"
  }
}

resource "null_resource" "post_creation" {

  triggers = {
    instance_id = aws_instance.web.id
  }

  provisioner "local-exec" {
    command = "echo EC2 instance created successfully"
  }
}

```

**Interview:**
In Terraform, we use null_resource when we need to execute some additional actions that are not directly related to creating infrastructure. 

For example, after creating an EC2 instance, we may need to execute a shell script, trigger an existing automation script or perform a post-creation task. For this, we can use null_resource with local-exec or remote-exec provisioners. 

We can also use triggers to execute the action again when a particular value, such as the EC2 instance ID, changes. However, in production, we generally prefer user data, Ansible or CI/CD pipelines because Terraform provisioners are difficult to track and manage reliably.

**Scenario-based interview questions**

| No. | Interview Scenario | Expected Concept |
|---|---|---|
| 1 | You created EC2 using Terraform. How will you install Nginx automatically? | `remote-exec` / User Data |
| 2 | You have a configuration file locally. How will you copy it to EC2? | `file` |
| 3 | You created EC2 and want to execute a shell script on your local machine. | `local-exec` |
| 4 | Before deleting EC2, you want to execute a cleanup command. | Destroy-time provisioner |
| 5 | Your remote-exec provisioner fails because SSH is not connecting. What will you check? | Connection configuration |
| 6 | Your provisioner script failed after EC2 creation. What happens? | Resource failure and taint/replacement behavior |
| 7 | Why do we avoid using provisioners in production? | Maintainability and reliability |
| 8 | Instead of remote-exec, what can you use to install software during EC2 launch? | User Data / cloud-init |
