### How to create Key Pairs for AWS using Terraform
Follow the instructions below to create Key Pairs and importing them into AWS.

#### Using PuttyGen to generate the Keys
In order to SSH into your EC2 instances, you will need to create a Key Pair. 

Without Keys, users will not be able to SSH as they will run into the error below:
![project1-permissiondeniedpubkey](https://user-images.githubusercontent.com/54485787/68992128-2325ae80-081c-11ea-96fc-2b07d7b930ce.PNG)

First, install and open PuttyGen. We will be using this to generate our Key Pair. Click on Generate. It will inform you to move your cursor around the PuttyGen window.
Once it is done generating your key, you will want to save your private key.
![project1-puttygenkeypair](https://user-images.githubusercontent.com/54485787/68992132-36d11500-081c-11ea-8bfd-2d7b6aebf848.PNG)

- ##### For Windows Users using PuTTY
	- Save the private key by clicking on "Save private key". You will be saving a .ppk file for you to use with PuTTY.
- ##### For Linux Users using the SSH command
	- Save the private key by clicking on  "Conversions" on the menu bar. Then click on "Export OpenSSH Key". Name your key and make sure to end it with ".pem". You will be saving a .pem file for linux users to use with SSH instead of having them install PuTTY.
	- ![project1-puttygenkeypem](https://user-images.githubusercontent.com/54485787/68992133-3d5f8c80-081c-11ea-8406-63980b1dab04.png)


In the "Public key for pasting into OpenSSH authorized_keys file:" window, copy every thing in the window and save it somewhere for you to paste it into the authorized_keys file later. If you somehow lose it, load your private key into PuttyGen again to retrieve your public key.

#### Using Terraform to import your Keys
Below is the syntax to use for importing your new key into AWS for use.
Syntax:
```
resource "aws_key_pair" "user" {
  key_name   = "user-key"
  public_key = "ssh-rsa <public key> <key comment>"
}
```
Paste the public key you copied into the appropriate section of the code. The key comment doesn't matter as much as far as I understand. This is usually where I put the name of the user who is going to use this key.
What this code will do is import your public key to AWS. ```key_name``` is the name of your Key Pair that will appear on the AWS console under "Key pair name". Now you are able to attach your key to any instance you create. Just make sure you add ```key_name = "<key-pair-name>"``` to your terraform ```aws_instance``` file.
