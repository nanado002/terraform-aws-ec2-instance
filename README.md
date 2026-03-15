markdown
# Terraform AWS EC2 Instance Module

This Terraform module creates an EC2 instance in an existing VPC subnet. It is designed to be reusable and to follow best practices.

## Usage

```hcl
module "ec2_instance" {
  source = "git::https://github.com/nanado002/terraform-aws-ec2-instance.git?ref=master"

  ami                         = "ami-0b6c6ebed2801a5cb"   # Ubuntu 24.04 LTS (us-east-1)
  instance_type               = "t2.micro"
  subnet_id                   = "subnet-12345678"
  vpc_security_group_ids      = ["sg-12345678"]
  associate_public_ip         = true
  key_name                    = "my-key"                  # optional
  name_tag                    = "my-app-server"
}
Requirements
Name	Version
<a name="requirement_terraform"></a> terraform	>= 1.0
<a name="requirement_aws"></a> aws	~> 5.0
Providers
Name	Version
<a name="provider_aws"></a> aws	~> 5.0
Inputs
Name	Description	Type	Default	Required
<a name="input_ami"></a> ami	AMI ID for the EC2 instance	string	n/a	yes
<a name="input_instance_type"></a> instance_type	EC2 instance type	string	"t2.micro"	no
<a name="input_subnet_id"></a> subnet_id	ID of the subnet where the instance will be launched	string	n/a	yes
<a name="input_vpc_security_group_ids"></a> vpc_security_group_ids	List of security group IDs to attach to the instance	list(string)	n/a	yes
<a name="input_associate_public_ip"></a> associate_public_ip	Whether to assign a public IP address to the instance	bool	true	no
<a name="input_key_name"></a> key_name	Name of the SSH key pair to associate (if any)	string	null	no
<a name="input_name_tag"></a> name_tag	Value for the Name tag	string	"app_server"	no
Outputs
Name	Description
<a name="output_instance_id"></a> instance_id	ID of the created EC2 instance
<a name="output_public_ip"></a> public_ip	Public IP address of the instance (if assigned)
<a name="output_private_ip"></a> private_ip	Private IP address of the instance
Important Notes
This module does not create a VPC, subnet, security group, or key pair. Those resources must be provided by the root configuration or other modules.

If key_name is not provided, the instance will have no SSH key; you will need alternative access methods (e.g., AWS Systems Manager Session Manager) to connect.

The AMI ID must be valid for the AWS region you are deploying in. The example uses an Ubuntu 24.04 LTS AMI in us-east-1.

Complete Example with Supporting Resources
Below is a full example that creates a VPC, public subnet, internet gateway, security group, and key pair before calling the module.

hcl
provider "aws" {
  region = "us-east-1"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

# Public subnet
resource "aws_subnet" "main" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
  tags = {
    Name = "public-subnet"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

# Route table for public subnet
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.main.id
  route_table_id = aws_route_table.public.id
}

# Security group allowing SSH
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Allow SSH inbound traffic"
  vpc_id      = aws_vpc.main.id

  ingress {
    description = "SSH from anywhere"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Key pair (optional – replace with your public key path)
resource "aws_key_pair" "mykey" {
  key_name   = "mykey"
  public_key = file("~/.ssh/id_rsa.pub")
}

# Call the module
module "ec2_instance" {
  source = "git::https://github.com/nanado002/terraform-aws-ec2-instance.git?ref=master"

  ami                         = "ami-0b6c6ebed2801a5cb"
  instance_type               = "t2.micro"
  subnet_id                   = aws_subnet.main.id
  vpc_security_group_ids      = [aws_security_group.web.id]
  associate_public_ip         = true
  key_name                    = aws_key_pair.mykey.key_name
  name_tag                    = "my-app-server"
}

output "public_ip" {
  value = module.ec2_instance.public_ip
}
License
MIT

text

