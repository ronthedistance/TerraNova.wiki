
## Setting up an EC2 Instance

Use the ```aws_instance``` resource to launch an EC2 instance in AWS. Some information you will need for writing your .tf file:

- ```ami``` (what type of operating system)
- ```instance_type``` (instance specs)
- ```vpc_security_group_ids``` (otherwise: default)
- ```subnet_id``` (otherwise: default)
- ```key_name``` (for SSH)

Example:
```
resource "aws_instance" "public" {

        ami = "ami-06d51e91cea0dac8d"
        instance_type = "t2.micro"
        
        vpc_security_group_ids = ["sg-###"]
        subnet_id = "subnet-###"

        key_name = "chococat"

        tags = {
                Name = "public"
        }

}
```
Here we are launching an EC2 instance with Ubuntu 18.04 (ami-06d51e91cea0dac8d) for its ```ami``` and we are using t2.micro as its ```instance_type```. We have an existing VPC (sg-###) that we can specify using ```vpc_security_group_ids``` and we want to assign it to a certain subnet_id (subnet-###).
We want to be able to SSH into the instance, so we added our key pair named "chococat" with the ```key_name``` option. We also added a tag to name our instance "public".


 We want this instance to be assigned a public IP and DNS name so we will add the ```associate_public_ip_address``` option to enable that feature.
 ```
 resource "aws_instance" "public" {

        ami = "ami-06d51e91cea0dac8d"
        instance_type = "t2.micro"
        associate_public_ip_address = true

        vpc_security_group_ids = ["sg-###"]
        subnet_id = "subnet-###"

        key_name = "chococat"

        tags = {
                Name = "public"
        }

}
```
