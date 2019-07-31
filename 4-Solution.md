# Approach

This solution must account for:

* The problems to be solved
* The acceptance criteria
* The quality strategy

In general, the actual implementation is not explicitly defined and is left to the development team inheriting the project. Additionally, technology stacks are only explicitly recommended if/when there is a specific advantage that directly addresses the problems to be solved, criteria or quality strategy.

###### _As this specific document is referencing work that has already been completed and is for demonstration purposes, a more prescriptive tone will be used._

## Domain Ontology

The domain ontology must define a framework upon which the Business and Information architectures can be defined. It maps the domains necessary and draws potential boundaries. It is represented here as a mind map. This will inform but not define the eventual Data architecture of each service as well.

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/mmv-mind-map.png)

>Note that Card Management is a larger domain than most. This data is heavily relational and by bringing it together in a single domain we avoid excessive service calls or distributed join scenarios. This actually solves one of the problems to solve listed. In the previous iteration of the product, these were separate services.


## Docker to Functions

To address the rising costs of the initial docker/kubernetes approach, this solution recommends a transition from docker to cloud functions, in this case Lambda. Usually, a specific implementation technology would not be explicitly defined; however, Lambda is the best choice and highly recommended as the following will illustrate.

The following factors are to be considered in the move from services to functions:

* Much of the technology already has a service based starting point and reuse where possible would be a time saver - don't start from scratch if you can avoid it
* Functions can be tricky to debug locally, it would be preferred if the new service architecture accounted for this problem
* In the existing docker based solution, routing is internally managed through service middleware but the container orchestration layer maps DNS specific http requests to the service. Something similar will need to be defined.

Lambda is a pay per request managed service. Given that this product has not hit a critical scale tipping point in terms of traffic, this model will dramatically reduce overall costs. At some point in the future, if the product load increases with deeper market penetration, it may become prudent to revert back to a docker based solution. This architecture supports both.

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/WrappedService.png)

> Note that an event publishing system has not been defined in the above. This would require a modification of this design which will be covered in the Data Analytics section.

### Gateway

In this pattern, the gateway is simply a proxy that routes all traffic to the function where it will then be routed internally as necessary.

### Function Wrapper

The Function wrapper is the actual cloud function spinning up the service within to map a request. In this case, Lambda.

### Event Handler

The Event Handler is a piece of code that encapsulates the service and maps the cloud function event to a request and the service response to a gateway compatible response. It would be possible to write this as a library; however, a well maintained open source version already exists for the AWS environment specific to the node.js stack: [Serverless-http](https://github.com/dougmoscrop/serverless-http).

### API + JSON-Schema Validator

The API should be completed prior to coding using a standardized approach. OpenAPI (swagger) is recommended. The benefit of a Swagger first approach is that development teams and partners waiting to integrate with the service can get started prior to the service being released. Additionally, OpenAPI is a subset of JSON Schema which means JSON Schema validators can be used to check incoming requests for compliance to the defined API. This further ensures that consuming partners are not surprised by new API integrations and allows the developing team to manage version changes within their code.

It should be noted that there is an entire subsection of discussion here around versioning and breaking changes specific to an API. To keep things brief, this approach advocates that APIs have semantic versioning and never break within a single version. To whatever degree possible, the best approach is when an API can be treated as immutable in terms of its contract until a new version is released.

* Here is an example of an API specification in OpenAPI 3: [QA Env: Registry Service](https://registryqa.mailmyvoice.com/swagger/)
* Another benefit of the OpenAPI standard is that there are a great many options available to auto-generate documentation. Here is an example of the same service using ReDoc: [QA Env: Registry Generated Doc](https://registryqa.mailmyvoice.com/api/)

### Middleware + Router

By containing a middleware layer within this function, we gain the benefits of having a traditional service despite launching it as a function. Specifically that means:

* Easier to debug locally during development
* Easier to include in a traditional CI pipeline because function specific infrastructure is not required to run the tests
* Easier to manage the domain of the service as all components are in a single project and accessible through a single code path - admittedly, pure function projects can also be structured in a similar way, but without the other benefits listed
* This approach allows for available middleware plugins such as authorization, validation, role based access, and others to be utilized very simply as though it were any other service
* This architecture allows the service to fallback to a tradtiional runtime approach if there is a problem with the functional infrastructure or if the cost benefit of going pure serverless swings the other way (would require a huge increase in requests): future proofing.

### Controller, Business Layer, and DAL

The point of this architecture is that the Controller, Business and Data Access layers are all constructed and maintained as they would be in any other service. They can now be unit tested and mock integration tested using the same strategy used for server/container based solutions.

### Differences to consider in this approach

* As a Lambda function your service will not need to start as it does when running on a server or container, you simply need to map the function event handler to your middleware. This means you'll likely need a new startup file. I recommend you have two in order to allow the option to run as both.
* Database connections from a cloud function can be tricky. You will want to ensure a retry (limited) and make sure that you handle potential errors appropriately. In AWS, any unexpected error results in the function shutting down with a 502 response to the gateway, which can be difficult to debug if you haven't provided yourself with good logging and monitoring.
* Monitoring a lambda function is more difficult than a docker container. It requires digging through CloudWatch or implementing a more robust system or 3rd party solution. Work with DevOps to identify a normalized solution to move forward with.
* Services running in a traditional infrastructure have the ability to run operations asynchronously even when no request has been made or if they have already responded. Functions, be they Lambda or otherwise are different. These are event triggered systems that stop functioning the moment they respond. This means that if your service does anything asynchronously after a response, it won't get done. You should refactor your code to avoid this pattern. Generally, this pattern is used to complete long running processes outside of the serialized request response time limit. Here are two strategies to accomplish the same goal:
    * Carve out the async functionality into its own function and trigger it using a state machine within AWS to manage the task and record the results. This approach is highly effective for data manipulation.
    * Reduce the overall volume of work done and attempt to fit it into the serialized call. Remember that a functional system is only limited in its performance by your code's efficiency and your budget. If you need to scale out a task that you might otherwise do behind the scenes, you can simply reimagine it as a series of serialized calls that happen repeatedly until it is done.
* Cold starts may impact your application. If your functions are not in a VPC, this will be a minimal issue. If they are, you will want to test your performance and code your Clients in such a way to ensure the user is not adversely effected if a call needs to be retried.

Another thing to keep in mind is that in a move to Lambda, an AWS solution, we still have to contend with our database existing inside Google Cloud. This is a simple network configuration to allow AWS Lambda functions access MongoDB. In the future, the database should migrate to AWS as well, but this is not expected to be an significant performance hit in the short term. _An assertion that should be tested and validated._

### Technologies Recommended:

* [Serverless Framework](https://serverless.com)
* [Serverless-http function wrapper](https://github.com/dougmoscrop/serverless-http)

These technologies make the proposed transitional architecture much simpler. I have written an article explaining the process here: [Porting Node Express K8 Services to Lambda with Serverless](https://medium.com/unitedeffects/porting-node-express-k8-service-to-lambda-with-serverless-a-few-extra-lessons-learned-a9dded3e6d11)


[next](https://github.com/theBoEffect/mmv-architecture-demo/wiki/5-Solution)