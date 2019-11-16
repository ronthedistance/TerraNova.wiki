
## Creating IAM Users
To create users, you would want to start off with ```aws_iam_user``` as your resource. Give this resource any name you would want to refer it to. In this example we will use ```users```.
```
#iam.tf
resource "aws_iam_user" "users"{

}
```
If you were to create a single user you would use ```name``` and specify the name of the user. But for creating multiple users, this would be a hassle. 
```
#iam.tf
resource "aws_iam_user" "users" {
        count = "${length(var.username)}"
        name = "${element(var.username,count.index)}"
}
```
Here we will be referring to an external .tf file that would contain our list of users. It will count the amount of names in the list and then create a new user for each name. Below is the list that iam.tf will refer to.
```
#variable.tf
variable "username" {
        type = "list"
        default = ["darren","ron","marcin"]
}
```
Now you have the user accounts created, but they aren't assigned permissions.

## Creating an IAM Group and Assigning Policies
We will be adding to the two existing .tf files that we created in the previous section. In the iam.tf we will be adding the following resources: ```aws_iam_group```,```aws_iam_group_policy_attachment```, and ```aws_iam_group_membership```.

- ```aws_iam_group``` to create and name an IAM group
- ```aws_iam_group_policy_attachment``` attach policies to an IAM group
- ```aws_iam_group_membership``` to add users to an IAM group

First, we will create a new IAM group and name it "My-Group":
```
# iam.tf
resource "aws_iam_group" "group" {
        name = "My-Group"
}
```
Now that we have an empty group, we will want to attach one or more policies to this group. For this example we will be adding multiple policies by using the variable.tf we created in the first section. We will need the Amazon resource name of these policies.
Create a new variable and name it ```iam_policy_arn```. Define it as a list and list the arns of the policies.
```
# variable.tf
variable "iam_policy_arn" {
        type = "list"
        default = [
                "arn:aws:iam::aws:policy/AmazonRoute53FullAccess",
                "arn:aws:iam::aws:policy/AmazonVPCFullAccess",
                "arn:aws:iam::aws:policy/AmazonEC2FullAccess",
                "arn:aws:iam::aws:policy/AWSLambdaFullAccess"
        ]
}
```
Now we can set up our group policies to the group "My-Group". Use the ```aws_iam_group_policy_attachment``` resource to attach  policies to an existing group. 
```
resource "aws_iam_group_policy_attachment" "policy" {
        group = "${aws_iam_group.group.name}"
        count = "${length(var.iam_policy_arn)}"
        policy_arn = "${var.iam_policy_arn[count.index]}"
}
```
```group``` is referring to the group instance we created using ```aws_iam_group``` which we named ```group``` and is pulling the name of the group we created: "My-Group". Then it counts the number of policies we have in our variables file to attach all of the policies listed.

## Adding Users to Groups
Now we will tell Terraform the names of the users that should exist or be added to the group. Use the ```aws_iam_group_membership``` resource to add users.
```
resource "aws_iam_group_membership" "team" {
        name = "group-membership"
        users = ["ron","marcin","darren","genna"]
        group = "${aws_iam_group.group.name}"
}
```
In our resource instance, we will manually list the names of the users that should be added to the group "My-Group".
