# What this course teaches:
* Recognize terminology and concepts as they relate to the AWS platform and navigate the AWS Management Console
* Covering foundational services, including Amazon Elastic Computer Cloud (EC2), Amazon Virtual Private Cloud (VPC), Amazon Simple Storage Service (S3), and Amazon Elastic Block Store (EBS)
* Learn about the security measures AWS provides and key concepts of AWS Identity and Access Management (IAM)
* Use AW database services, including Amazon DynamoDB and Amazon Relational Database Service (RDS)
* Understand AWS management tools, including Auto Scaling, Amazon CloudWatch, Elastic Load Balancing (ELB), and AWS Trusted Advisor

# Cloud Computing Benefits:
* Replaces upfront capital infrastructure expenses with low variable costs that scale with your business
* No need to plan for servers or other IT infrastructure months in advance!
* It's instant!

# Amazon Web Services
* About 10 years in the making (est. 2006)
* AWS = enable businesses and developers to use web services to build scalable, sophisticated applications
* It's everything a business needs to be successful on the internet

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/81774d1f440e43295ace3d079dde21bfdbb6a6c4/AWS.jpg)

# Module 1: Intro to AWS Cloud Computing
* Mission: Enable customers to use web services to build scalable, sophisticated services
* Web services = "the cloud"
* AWS is constantly innovating
* Decentralized teams that develop and launch based on customer interactions/needs
* Instantly available features pushed
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/e0581feed6ecfcbc40f0e4ac96cce9cd5a99c94f/AWS%20features%20and%20functions.jpg)
* AWS customers all come from different sectors: enterprise, startup, public sector
* Cloud is the new norm
## 6 advantages & benefits of AWS cloud computing:
1. Trade capital expense for variable expense (only pay for what you use/need)
2. Benefit from massive economies of scale (lower pay-as-you-go prices; S3 has continually become cheaper to provide storage)
3. Stop guessing capacity (AWS can Auto-Scale to dynamically add servers to support utilization on demand - then remove those servers when demand goes down - everything is automated)
4. Increase speed and agility (companies want fast iteration and adaptation; keeps them competitive; fail early and fail fast)
5. Stop spending money on running and maintaining data centers (focus on your customers instead of stacking servers)
6. Go global in minutes (deploy around the world in just a few clicks; lower latency at minimal cost)
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/a2d379e2073afb4f5b5f679cfbde5fa679e0be9d/benefits%20of%20AWS.jpg)

## AWS Core Infrastructure and Services
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/61649c8358b2a2d3687cc3d866785eb5a015af87/traditional%20vs%20aws.jpg)

## AWS cloud computing can be broken down into 3 critical layers: platform services, foundation services, and infrastructure
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/8d242254a267ced460ec898c22dc3b0c45551422/aws%20cloud%20computing%20layers.jpg)

### 1) AWS Foundation Services
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/110eb3f167281b04e1143d8690c309efbd5d6182/aws%20foundation%20services.jpg)

### 2) AWS Platform Services
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/56b5e2159564401c2fe92022a7bd77a696c729ae/aws%20platform%20services.jpg)

### 3) AWS Global Infrastructure
* How do you choose a region? 1. Latency, 2. Regulatory compliance control, 3. Cost, 4. Service availability
* AWS Regions = geographical regions that contain multiple availability zones (AZs) (2+ AZs)
* Availability zone (AZ) = multiple data centers clustered in a region
* Each AZ is designed to be isolated from other AZ failures
* Region is made up of 2+ AZs
* The benefit of having multiple AZ in a region is that if one fails, your services will still go uninterrupted because other AZs in that region will not be affected
* There are 50+ AWS edge locations: local points-of-presence commonly supporting AWS services like Amazon Route 53 or Amazon Cloud Front
* Edge locations help reduce latency
* Edge locations improve performance
* Edge locations route all content requests, and edge locations make sure content is delivered with the best possible performance

# Module 2: Foundational Services - Compute, Storage & Networking (EC2, VPC, S3, EBS)
## EC2 = Elastic Compute Cloud = Core of AWS Services
* Virtualized server
* Resizable compute capacity
* Complete control of your computing resources
* Reduces the time required to obtain and boot new server instances to minutes
* Simple web interface, minimal friction
* True virtual computing environment
* Launch, load, manage, run almost instantly
* You pay for what you use 
* Options: Linux or Windows
### Steps to launch an EC2 instance:
1. Determine which AWS Region you will use
2. Launch an Amazon EC2 instance from a pre-configured AMI (Amazon Machine Image)
3. Choose an instance type based on: CPU, memory, storage, and network requirements. What is an instance type? A pre-configured hardware specification of your instances.
4. Configure network, IP address, security groups, storage volume, tags, and key pair (so you can log into your EC2 instances)

## AMIs and EC2 Instances
* AMI allows you to launch EC2 instance(s)

AMI is a template that contains software configurations. You use it to launch an EC2 INSTANCE, which is a copy of the AMI, running as a virtual server on a host computer in the AWS data center. You can launch as many instances from an AMI as you wish.

It includes:
1. A template (for the root volume for the instance) (e.g. an OS, an app server, and applications)
2. Launch permissions (to control which AWS accounts can use the AMI to launch instances)
3. A block device mapping (to specify the volumes that attach to the instance when it's launched)

You can create your own AMI by customizing the instance you launch from a public AMI > Save the configuration as a Custom AMI

You can buy, share, and sell AMIs.

## Instance Store and EBS

# Module 3: Security, Identity, and Access Management - IAM
# Module 4: Databases - Amazon DynamoDB and Amazon RDS
# Module 5: AWS Elasticity and Management Tools - Auto Scaling, Elastic Load Balancing, Amazon CloudWatch, and AWS Trust Advisor