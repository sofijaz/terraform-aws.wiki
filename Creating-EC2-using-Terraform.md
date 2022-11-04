sudo wget https://releases.hashicorp.com/terraform/1.3.3/terraform_1.3.3_linux_amd64.zip \
unzip terraform_1.3.3_linux_amd64.zip \
sudo mv terraform /usr/local/bin/ \
terraform --version

mkdir aws_dir && cd aws_dir \
sudo vim terraform_config.tf \
vim terraform_config.tf

-Specify the access & secret keys and region
 provider "aws" { \
 access_key = "AKIA5VALB64WJ7Q4W7JN" \
 secret_key = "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" \
 region = "eu-central-1" \
 } \
-Specify details of the ec2 instance \
 resource "aws_instance" "instance1" { \
 ami = "ami-070b208e993b59cea" \
 instance_type = "t2.micro" \
 tags = { \
 Name = "inst1" \
 } \
 }
 

terraform init \
terraform plan \
terraform apply 
