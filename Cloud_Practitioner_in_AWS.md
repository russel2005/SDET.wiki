Cloud Practitioner in AWS:
Overview: 
•	Understanding how to interact with AWS services
•	Examining services and best practices around security
•	Reviewing categories of core AWS services
•	Architecting fault tolerant application with AWS services
•	Examining policies that govern how we can leverage AWS.
Interacting with AWS services 3 different ways:
1.	AWS Console: Users can leverage their browser to configure resources.
2.	AWS CLI: command line access for administering AWS resources.
3.	AWS SDK: programmatic access to manage AWS resources. SDK available many languages, java, .net, js, python, node.js, ruby, go, c++.
Networking & Content Delivery: 
1.	Route 53
2.	VPC
3.	Direct Connect
4.	API Gateway
5.	CloudFront
6.	Elastic Load Balancing
Route 53: 
•	Domain name service (DNS)
•	Global AWS service (not regional), this is exception.
•	Highly available application
•	Enables global resource routing
VPC: Amazon virtual private cloud
A logically isolated section of the AWS Cloud where you can launch AWS resources in a Virtual network that you define.
•	Enables virtual networks in AWS
•	Supports IP4 and IP6.
•	Allows for configuration of
o	IP address range
o	Subnets (support public and private subnets)
o	Route tables
o	Network gateways
a.	Supports public and private subnets
b.	Can utilize NAT for private subnets
c.	Enables a connection to your data center
d.	Can connect to other VPC’s
e.	Supports private connections to many AWS services.

Direct Connect: 
A cloud service solution that makes it easy to establish a dedicated network connection from your premises to AWS.
API Gateway:
	Fully managed API management services (authentication and authorization)
	Directly integrates with multiples AWS services
	Provide monitoring & metrics on API calls
	Supports VPC and on-premise private applications
CloudFront:
	Content delivery network (CDN)
	Enables user to get content from server
	Supports static and dynamic content
	Utilizes AWS edge locations
	Includes advanced security features
o	AWS shield for DDoS
o	AWS WAF (Wave Application Firewall)
Elasticity:
The ability for the infrastructure supporting an application to grow and contract based on how much it is used at a point in time.
Elastic Load Balancing:
•	Distributes traffic across multiple targets. Route user to different location.
•	Integrates with EC2, ECS, and Lambda
•	Supports one or more Available Zone in a region.
•	Three types of load balances:
o	Application load balancer
o	Network load balancer
o	Classic load balancer

Security on AWS:

