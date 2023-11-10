### API: REST vs SOAP
### SOAP(simple object access protocol): for financial service, payment gateways, telecom service, 
*	only allows XML, SOAP can work any application layer protocol, like HTML, SMTP, TCP, or UDP. 
*	API calls can’t be cached & high security, confidential data being passed
*	XML file consist 1) Envelope(required), 2)Header(optional), 3)Body(required), 4)Fault(optional)
### REST(Representational State Transfer): public API’s for web services, mobile services, social networks
*	architecture allows API to deliver data in multiple formats like text, HTML, XML, JSON, etc. 
*	only HTTP protocol. Less security
*	API calls can be cached.

* GET = 200 >400, 404(pg not found)
* POST = 201(created)>409(conflict)
* PUT = 200>204(no content) create, replace, update, override the existing resource.
* DELETE = 200> 204>405(method no allowed)
* PATCH = replace specific entries.
* HEAD = must not return the response body.
5xx means that it is a server issue, whereas 4xx means that the client did something wrong

### PUT vs POST vs PATCH?
* 1) PUT is replace an existing resource
* 2) POST creates a new resource
* 3) PATCH is applied the partial modification to resource

### Authentication vs Authorization?

**Authentication**
* 1) who you are, the process of identifying a user.	
* 2) Occurs before authorization.

**Authorization**
* 1) what you can do, like what permission/ privilege to resources you have
* 2) Occurs after authentication.
* 3) Authorization> Can be assigned by user name or by role. What all users can perform? Ex: Read, Write, Delete.

### What is OAuth2?
* a)	OAuth is an open standard for access delegation. It is not authentication only, its access delegation (grant of authority by one party to another). It is not an authentication protocol/framework, actually, it is authorization standard.
* b)	OAuth provides to clients a “secure delegated access” to server resources on behalf of a resource owner

### PATH param VS QUERY param?
* Query param: this is most of the time optional but it depends on API, it defines after '?' mark. `key' and `value` format. example: `https://api.trello.com/1/boards/1234?name=my new board name`
note: it is not part of the path, it is additional information when we calling the resource.
* PATH param: it defines before '?' mark. 
example: `https://api.trello.com/:apiVersion/boards/:id?name=my new board name`
* note: here `apiVersion` and `id` is path param. and use ':' before the key. we can't disable the path param.
====================Bearer Token test===============================
`#`

`import requests`

`def get_bearer_token(client_id, client_secret, username, password, token_url):`
    `# Set up the data for the token request`
    `token_data = {`
        `'grant_type': 'password',`
        `'username': username,`
        `'password': password,`
    `}`

    `headers = {'Content-Type': 'application/x-www-form-urlencoded', }`
    `auth = (client_id, client_secret)`
    `response = requests.post(token_url, data=token_data, headers=headers, auth=auth)`

    `# Check if the request was successful`
    `if response.status_code == 200:`
        `token = response.json().get('access_token')`
        `return token`
    `else:`
        `print(f"Token request failed with status code {response.status_code}")`
        `return None`

`### Replace these values with your actual client credentials and authentication details`

    `client_id = 'your_client_id'`
    `client_secret = 'your_client_secret'`
    `username = 'your_username'`
    `password = 'your_password'`
    `token_url = 'https://example.com/token'  `

`### Get the Bearer token`

`bearer_token = get_bearer_token(client_id, client_secret, username, password, token_url)`

`### Use the obtained Bearer token in your API requests`

`if bearer_token:`
    `api_endpoint = 'your_api_endpoint_here'`
    `headers = {'Authorization': f'Bearer {bearer_token}'}`
    `response = requests.get(api_endpoint, headers=headers)`

    `if response.status_code == 200:`
        `print("Request successful")`
        `print(response.json())`
    `else:`
        `print(f"Request failed with status code {response.status_code}")`
        `print(response.text)`
