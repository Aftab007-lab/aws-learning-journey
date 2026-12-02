Lesson 1: What is Cloud Computing?

1. What is Cloud Computing?
Cloud computing is the delivery of computing services over the internet, allowing users and organizations to access resources such as servers, storage, databases, networking, and software without owning and maintaining all the physical infrastructure themselves.

Let's understand this with a simple example.

Imagine a company wants to launch a website.

It needs:
- A server to host the website.
- Storage to store files and images.
- A network to connect users to the website.
- Security to protect its infrastructure.
- Backup and monitoring systems.
Traditionally, the company would purchase physical servers, install them in a data centre, configure networking, and maintain the infrastructure.

With cloud computing, the company can rent these resources from a cloud provider such as AWS
.
<img width="2240" height="1260" alt="image" src="https://github.com/user-attachments/assets/cde04725-f983-43d9-8a62-6eb50913a7fc" />

For example, instead of purchasing a physical server, the company can launch a virtual server using Amazon EC2.

The company uses the server and pays according to its usage and pricing model.

Remember: Cloud computing does not mean that physical servers disappear. Those servers still exist, but the cloud provider owns and manages the underlying infrastructure.

2. Traditional IT vs Cloud Computing
Let's compare how a company operates its infrastructure.
Traditional IT (On-Premises)

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/133f9d73-532d-4d4d-8637-31aab561b928" />

- Company purchases physical servers.
- Company maintains its own data centre.
- Company manages hardware failures.
- More upfront investment.
- Expanding capacity can take days or weeks.
  
  Cloud Computing
  <img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/f91be660-b666-4b2b-9b75-9985f83b3133" />
    
  smartlearnit.com
- Company rents computing resources.
- Cloud provider manages physical infrastructure.
- Resources can be provisioned on demand.
- Usage-based pricing is available.
- Capacity can be scaled more quickly.

Real-world example:
Suppose an e-commerce company receives 10,000 visitors daily, but during a festival sale, visitors increase to 100,000.
- Traditional IT: The company may need to purchase additional servers in advance.
- Cloud: It can increase computing capacity to handle additional traffic and reduce it when demand falls.
This ability to increase or decrease resources is called scalability.

3. Why do companies use Cloud Computing?
There are several important reasons:
1. Cost savings: Avoid large upfront hardware investments. Cloud services still have operating costs, and poor resource management can become expensive.
2. Scalability: Increase or decrease resources according to demand.
3. High availability: Deploy applications across multiple locations to improve resilience.
4. Global reach: Deploy applications closer to users in different geographical regions.
5. Backup and recovery: Use cloud services to store backups and support disaster recovery.
6. Speed: Launch infrastructure in minutes rather than waiting to purchase and install physical hardware.

4. Important characteristics of Cloud Computing
These are important concepts for AWS interviews and certifications.
Characteristic	Meaning
On-demand self-service	Create resources when needed.
Broad network access	Access services over a network using supported devices.
Resource pooling	Provider shares underlying infrastructure among customers with isolation.
Rapid elasticity	Quickly increase or decrease resources.
Measured service	Usage is monitored and billed according to the pricing model.

Let's understand two especially important terms.

Elasticity: Automatically or quickly adjust resources according to changing demand.

Pay-as-you-go: Pay based on the resources and services you consume, subject to the service's pricing model.

**5. Advantages and disadvantages**

Advantages
- Reduced need to purchase physical hardware.
- Flexible resource allocation.
- Faster infrastructure deployment.
- Global availability options.
- Managed services reduce operational effort.
Disadvantages
- Internet or network connectivity may be required.
- Uncontrolled usage can result in unexpected bills.
- Misconfigured security can expose resources.
- Migration from on-premises systems can be complex.
- Vendor dependency and service limitations must be considered.

**6. Where does AWS fit in?**
<img width="627" height="489" alt="image" src="https://github.com/user-attachments/assets/a792585a-a282-405c-ae8f-e9416447ebf7" />

Amazon Web Services (AWS) is a cloud computing platform provided by Amazon.

It offers services such as:
Requirement	AWS service	Purpose
Virtual server	EC2	Run applications
Object storage	S3	Store files and objects
User permissions	IAM	Manage access
Virtual network	VPC	Create isolated networks
Load balancing	ELB	Distribute traffic
Monitoring	CloudWatch	Monitor resources

You have already used several of these services in our first AWS project. We'll revisit them properly, starting from the fundamentals.

**7. Interview-ready answer**

Question: What is Cloud Computing?
"Cloud computing is the delivery of computing resources such as servers, storage, databases, and networking over the internet. Instead of purchasing and maintaining physical infrastructure, organizations can use resources from cloud providers like AWS based on their requirements. It provides benefits such as scalability, flexibility, faster deployment, and usage-based pricing."

Your Lesson 1 Notes
This is the content to save as:

01-cloud-fundamentals/cloud-computing.md

The lesson above covers the main concepts. Keep these five points in mind:
1. Cloud computing delivers computing resources over a network.
2. AWS is one of the major cloud providers.
3. Cloud providers own and maintain the physical infrastructure.
4. Scalability allows resources to grow or shrink.
5. Pay-as-you-go pricing does not mean cloud services are automatically free.
