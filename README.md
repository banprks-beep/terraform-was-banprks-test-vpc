# terraform-aws-vpc

## Overview


This Terraform module creates an AWS VPC with a given CIDR block. It also creates multiple subnets ( public and private), and for public subnets, it sets up an Internet Gateway (IGW) and appropriate route tables.

## Features 

- Creates a VPC with a specified CIDR block
- Creates public and private subnets
- Creates an Internet Gateway (IGW) for public subnets
- sets up route tables for public subnets

## Usage
```
module "vpc" {
    source = "./module-vpc"

    vpc-config = {
      cidr_block = "10.0.0.0/16"
      name = "your_vpc_name"
    }

    subnet-config = {
      #key={cidr, az}
      public_subnet = {
        cidr_block = "10.0.0.0/24"
        az        = "ap-northeast-3a"
        #To set the subnet as public, default is private
        public = true
      }
      
      private_subnet = {
        cidr_block = "10.0.1.0/24"
        az = "ap-northeast-3b"
      }
    }
}





```