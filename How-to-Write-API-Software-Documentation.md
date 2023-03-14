API documentation's target audience is developers.

# What is an API?
* API = application programming interface
* Always picture 2 apps when thinking of API - they want to speak to each other
* API allows App A to talk to App B - exchange data
* API allows two different software applications to interact with each other. Using the API these applications can exchange data in a reliable way.
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/c2100b1c17ad26c2282dd448985498ab2909387d/api%20graphic.jpg)

# Benefits of using API
* By using an API, the applications can gain immediate access to software modules and functionality that is already developed by another application. This way you can leverage and reuse existing functionality from another application in the context of your own app, allowing you to offer more functionality to your customers
* You are reusing others' code to build on top of it and develop new, customized features
* App A gains direct access from App B, and instantly get a result back
* Provides standardized functionalities

# How does an API work?
* When using an API, an application first sends a REQUEST to use the functionality. The receiving application performs all the WORK and in the end, returns a response
* REQUEST -> WORK -> RESPONSE/RESULT

# Who creates APIs and API documentation?
* Usually you must be the developer who created the API to be able to explain how the API works
* Usually the technical writers are not the developers but are a part of the team of developers who creates the API
* As a consequence, a technical writer would focus on writing documentation about using the API
* As a TW, you need to have a constant feedback loop with the Developers

# What is API documentation?
* A type of software documentation that explains:
* What can the API do for me? 
* What functionality does it offer and what work can it do for my application?
* How to connect to the API
* How to authenticate myself, once connected to the API
* What are the types of requests I can send to this API? What are their parameters?
* What are the types of responses I can expect to receive once the API request is processed?
* What will be the result I can expect in the end?

# Types of APIs
* "Standard" API - direct connection protocol
* Web API popularized APIs in general 
* Web API transfers the request and response via HTTP on the web
* The internet allows for requests/responses to be almost instant from anywhere in the world

# Who reads API documentation?
* Only developers read the API documentation
* End users need end-user guides
* Documentation about the API is what you call "developers' documentation" - it is for a target audience of SOFTWARE DEVELOPERS
* To properly use the API, developers need to know the technical details of the API

# API Documentation Examples
* Stripe is cited frequently as one of the best examples of high-quality API documentation
* https://stripe.com/docs/api
* SAPs API doc: https://api.sap.com/api/storage_manager/resource
* Apple's API doc: https://developer.apple.com/documentation/
* FB's API doc: https://developers.facebook.com/docs/
* Google's API doc: https://developers.google.com/workspace/products

The goal is to basically document the POST (request) and the RESPONSE (what the developer gets back from the request)
The explanation describes how to call and what to expect, any errors they may come across, what parameters you need, etc

# API documentation framework
* First is to automatically generate documentation from the API design annotations themselves
* Use tools such as: https://swagger.io/solutions/api-documentation/
* Then write the rest of the documentation

# Mandatory pieces of API documentation:
1. How to access the API
2. What type of requests the API accepts
3. What type of responses the API returns

## Step 1: Accessing the API
Describe how to authenticate and access the API programmatically in the supported languages
Stripe has a very good example of this. You can toggle which programming languages you are coding with: https://stripe.com/docs/api

## Step 2: Requests
Provide information about: 
* Functionality and modules provided via the API
* Details about the requests to access the functionality - parameters, syntax, samples

## Step 3: Responses
Describe what the API response will look like.
Don't be afraid to include error messages. What types does it return? Integer? String? JSON?

# Testing the API
Tools for using APIs - which tools can we use to test what our API calls actually do?
You can trigger API calls using POSTMAN. You can construct requests, provide parameters, trigger, and get a response.
This is how you will validate API behavior without having to develop a client application.

# Writing API documentation using Swagger UI

## What is Swagger?
https://swagger.io/

Swagger is a one-stop shop for developers who have to provide API documentation.
Swagger is an API development platform that brings together capabilities of the open-source Swagger framework, as well as additional capabilities that allow you to:
* Build
* Document
* Manage
* Deploy
APIs

## Benefits of using Swagger 
Write as you design approach:
* Create a new REST API (REST is used when your API will be used over the internet; Representational State Transfer)
* Document it while designing your REST API in Swagger
* Predefined tools that avoid the need to write directly in JSON or YAML

## 7 Steps to writing API documentation using Swagger

### Step 1: Create a new API
* Create your account on SwaggerHub: https://app.swaggerhub.com/home

Steps:
1. Choose Create New
2. Choose Create New API
3. In the dialog that appears, enter your sample API details. 
4. Choose Create API button

Result:
Your new API appears in the list of APIs under My Hub.

### Step 2: Create the API introductory page
1. Under My Hub, select your newly created API.
2. Click on Open to Edit that appears. Your API is loaded in the Swagger UI editor tool.
3. Enter the API summary information. Make it clear what is the intended use of the API. This is like a landing page for your API documentation for people who see it for the first time. Make it easy to follow. 
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/947e4331f9fd0ba1ac4b0f5ca9165065e295657b/swagger%20ui%20editor.jpg)

Edit the API contacts and links to further document
1. Make it clear whom to contact in case of questions about the API.
2. Provide a link to your further documentation - getting started guide, tutorials, end-user guides, etc, that are NOT a part of the API documentation itself.

Remember the documentation framework steps - supply information about the connection and authentication mechanism to connect to the API. 
![](https://github.com/HiEdithGomez/software-documentation-samples/blob/main/swagger%20ui%20editor%202.jpg?raw=true)

### Step 3: Define the tags of your API
To make your content well-structured and organized, you can tag content with metadata. For example, if your content is relevant for admins, you can create a tag to cluster information about these roles
![](https://github.com/HiEdithGomez/software-documentation-samples/blob/main/swagger%20ui%20editor%203.jpg?raw=true)

### Step 4: Define the API operations and paths
1. Define which operations your API supports (GET, SET, POST, DELETE, etc) - it's a predefined list that's not very long
2. Define the path (endpoints) in the URL that was defined to access this part of the API (/path). Functionalities are stored in dedicated endpoints/paths.
3. Define the tags (if applicable) to use for this path (admin, developer, student, etc)
4. Write a short summary and a more detailed description of this part of your API. *This is usually the most important for developers.
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/b9fb63efcf659efedcd1b412fc44dfc16d89cdf7/sample%20api%20documentation.jpg)

### Step 5: Document the API parameters
1. Define the parameters of the API requests
2. Define how the parameter is received
3. Define the parameter name in its description
4. Define if the parameter is mandatory (required: true) or optional (required: false)
5. Define additional parameter properties, as required
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/09dfc805f92a1f6c243a9fc2b7e2f364a337b8c4/swagger%20ui%20editor%204.jpg)

### Step 6: Document the API responses
1. Define which are the responses that your API returns.
2. Define response codes and error response codes that the API returns. 
Example: Return code 200 is good. Return code 400 is an error.
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/bbfc8dfe47bde413c86d3f171b9384b1dd0488e3/swagger%20ui%20sample%20response.jpg)

### Step 7: Export the API documentation
Choose _Share and Collaborate_ button. This gives you a shareable URL that points to your documentation.

# Writing API Documentation Using Postman and GitHub Wiki Pages
Tools:
* Postman - to test APIs; you can use the browser version or download it 
* GitHub - wiki page documentation
* Stripe API - sample API to document (https://dashboard.stripe.com/test/dashboard)

## What is Postman?
* https://www.postman.com/
* Postman is an API platform for building and using APIs. Postman simplifies each step of the API lifecycle and streamlines collaboration so you can create better APIs - faster.

## Step 1: Fork the Stripe API in Postman
1. Logon to Postman
2. Search for "stripedev"
3. On StripeDev page, click on Stripe Developers workspace
4. Fork it in your local workspace (so you can start using the API)

## Step 2: Obtain your Stripe API key
1. Logon to Stripe
2. Search for "api keys." 
3. Select the option Developers -> API keys
4. Reveal and copy the secret key

## Step 3: Define the Postman test environment to use
1. In Postman, navigate to Environments.
2. Create a new one and define a new variable, called "secret_key."
3. As value of the secret_key in Postman, copy/paste your Stripe API secret key.
4. Set the newly setup environment as the one to use in Postman.

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/c39419bdb3bbc6d7757d07ce16ca521e59ce2322/create%20secret%20key%20value%20in%20new%20stripe%20postman%20environment.jpg)
* Make sure your new environment is selected on the top right as the environment you will be working on. Click Save.

## Step 4: Complete the Environment Setup in Postman
Now we have to use the secret key variable as an authentication token.
1. Under Collections, choose the forked Stripe API collection.
2. Open "Stripe API" and under Authorization choose Type "Bearer Token"
3. As the Token, type: {{secret_key}} . Save.

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/226e9139bdab5965472f1cf696fd2b7a739495e0/define%20bearer%20token%20in%20postman%20for%20stripe%20api.jpg)

This is how our application is authenticated.

## Step 5: Start Using the Stripe API library in Postman to Perform tasks and Document these in GitHub Wiki
Create a new repository in GitHub to start a Wiki.
Start planning out your documentation, answering all the essential questions about the Stripe API. How to use it, how to connect to it, how to authenticate, what requests you can send, what responses you can expect, etc.

Stripe Functionality: start explaining WHAT you can do with Stripe API. Why use it? Check balance, create charges, create events, disputes, etc.

![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/c4d269e0b474e56c49d77054138d8072f3a9e3f7/sample%20stripe%20api%20documentation%20in%20github%20wiki.jpg)

Stripe API `GET {{baseUrl}}/v1/balance` example
![](https://raw.githubusercontent.com/HiEdithGomez/software-documentation-samples/a8808faef7d688168f945b2720e3d40b77639590/stripe%20api%20send%20balance%20example.jpg)
If the developers want to specify parameters, then you need to document those as well. Write what the possible parameters are, add them to the KEY and VALUE Query Params as seen above in Postman, hit Send, and document the Response.