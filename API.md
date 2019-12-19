API: REST vs SOAP
SOAP(simple object access protocol): for financial service, payment gateways, telecom service, 
•	only allows XML, SOAP can work any application layer protocol, like HTML, SMTP, TCP or UDP. 
•	API calls can’t be cached & high security, confidential data being passed
•	XML file consist 1) Envelope(required), 2)Header(optional), 3)Body(required), 4)Fault(optional)
REST(Representational State Transfer): public API’s for web services, mobile services, social networks
•	architecture allows API to deliver data in multiple formats like text, html, xml, JSON etc. 
•	only HTTP protocol. Less security
•	API calls can be cached.
GET = 200 >400, 404(pg not found)
POST = 201(created)>409(conflict)
PUT = 200>204(no content) create, replace, update, override the existing resource.
DELETE = 200> 204>405(method no allowed)
PATCH = replace specific entries.
HEAD = must not return response body.
5xx means that it is a server issue, whereas 4xx means that the client did something wrong


Authentication vs Authorization?
1)Authentication> who you are, the process of identifying a user.	
1)Authorization> what you can do, like what permission/ privilege to resources you have
2)Authentication> Occurs before authorization	
2)Authorization>  Occurs after authentication

3)Authorization> Can be assigned by user name or by role.
What all user can perform? Ex: Read, Write, Delete.
