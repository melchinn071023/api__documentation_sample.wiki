This is the technical writing portfolio of Mel Chinn.
# Sample Stripe API documentation.

### Introduction: 
## What is all about Stripe? 
> Stripe is a suite of APIs powering online payment processing and commerce solutions for internet businesses of all sizes. Accept payments and scale faster.

###  Does it use RESTFUL Representation?

> The Stripe API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). Our API has predictable resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

### What can the target audience of developers expect? 
<img width="113" alt="image" src="https://github.com/melchinn071023/api__documentation_sample/assets/143894822/5eae37d7-9e83-4210-a3a0-fd0a27746448">


### What can you use this API for?
> Financial management of online payments.

### How to Connect to the Stripe API?
<img width="347" alt="image" src="https://github.com/melchinn071023/api__documentation_sample/assets/143894822/f5ee2164-80db-48ec-a0d4-37e6752374f5">

* You will need to also register for account on stripe.com to be able to gain full access. 

### How to obtain your Stripe API key? 
* Create account with Stripe.com
* Search for API Keys
* Open for Developers > API Keys
* Find your "Secret Keys
* Now you can authenticate your application in a secure manner.


.....go there.....do that.....obtain the API key
Stripe API supports the following types of authentication
....bearer token
...explain and give example of what it will look like:  
"Authorization: Bearer sk_test_51Nlw8nHQ7qoEwu9uO7aU68HgnoyAnrV5n2slXzPa67K6vsQiKnuI6WUvnNFdjt3MuorHcBXYBXYlX7CN8sdVhLpE00y5zpno1S"

# # Requests and Responses of Stripe API

Now you can authenticate your application in a secure manner.


.....go there.....do that.....obtain the API key
Stripe API supports the following types of authentication
....bearer token
...explain and give example of what it will look like:  
"Authorization: Bearer sk_test_51Nlw8nHQ7qoEwu9uO7aU68HgnoyAnrV5n2slXzPa67K6vsQiKnuI6WUvnNFdjt3MuorHcBXYBXYlX7CN8sdVhLpE00y5zpno1S"

# # Requests and Responses of Stripe API

# #  What are the requests that you can use?
....
# #  What responses can I expect?

# # Why did I connect to this API in the first place?
......To use its functionality
.....What can you do with this particular Stripe API?
.....As a developer using Stripe API you can for example:
........Goal was to describe one function that Stripe API can achieve:
# check the balance on a credit card
## you can use the balance request to get the available balance on the credit card
## get operation is only possible for this request
## endpoint for this operation:
`{{baseUrl}}/v1/balance `
