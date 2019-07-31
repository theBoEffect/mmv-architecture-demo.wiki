# Acceptance Criteria

## UI Mocks

* The majority of the screens have been mocked: https://marvelapp.com/9cde69h
* Additional screens here (requires login): https://marvelapp.com/project/3285553/

## High-Level Criteria

* As a guest, I should be able to register for MailMyVoice with an email address, my facebook login or my United Effects login.
* As a guest, I should be able to search for catalogs by keywords across both catalogs and the cards those catalogs hold.
* As a guest, I should be able to browse public catalogs.
* As a guest, I should be able to browse public postcards.
* As a guest, I should be able to select public postcards and walk through the send workflow, selecting recipients and paying for the card to be printed and mailed.
* As a guest, I should be able to create and send my own postcards even though they can't be saved for others to use.
* As a guest, I should be able to send my postcards to my elected representatives or a custom address.
* As a guest, I should receive a confirmation email once a postcard is sent.
* As a user, I should be able to do everything a guest can do.
* As a user, I should be able to create a catalog with a hero image, name, and custom URL.
* As a user, I should be able to save postcards to my catalog for others to browse and send.
* As a user, I should be able to upload and save a library of images to use with my catalogs.
* As a user, I should be able to apply an image from my library to my postcards.
* As a user, I should be able to save my personal information and upload a profile photo.
* As a user, I should be able to mark my catalog or any postcard private.
* As a user, I should see a history of postcards sent and my receipts.

In addition to the above criteria, the system should be able to provide real time data to answer the following questions:

* How many people purchase any given saved postcard?
* How many of a single postcard are sent from each US region?
* Which representatives receive the most postcards in total?
* Which representatives receive a given postcard and how many of that card did they receive?

# Testing Strategy

My approach to quality within a project composed of decoupled interfaces is similar to that of the standard quality pyramid with the addition of a distinct phase referencing mocked integrations. This is made possible because in general, I recommend a functional style approach to developing decoupled systems (something that can be achieved with dependency injection in traditional OO languages as well but with more overhead). Ultimately, the point of a functional programming approach is to create small testable functions that take a predictable structured input and then produce a single output. This allows the functions to then be strung together in various ways to achieve different outcomes depending on the similarities of the workflow in question. This also allows strung together units to be tested as fully integrated components as long as we know what the input should be, something we can mock. In many ways, this can be a time saver if we can predict enough of the general integrations because an explicit mocked integration test will implicitly test many of the functional units of your code.

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/QualityPyramid.png)

## Unit Testing

Unit level testing of the code requires that the code itself be structures in a way that allows discrete units to be isolated and referenced. At a service level, this means that the code must be laid out in a simple to follow structure with clearly defined and separated functional areas such as Router, Controller, Business, and Data Access. A framework will be required. Assuming the stack to be Node.js, common frameworks would either be Mocha or Jest. Unit tests should be executed as part of a CI/CD build pipeline before the code is released into any environment.

## Mocked Integration Testing

Mocked Integration Testing allows a service to be tested against potential external inputs while still isolated as part of a CI/CD build pipeline. Types of mocked interfaces could include http requests, external authentications, database connections, and other dependencies. The service should be designed as a stateless ephemeral unit that can have these interactions mocked and reliably test the outcomes even before deployment. This is true of the decoupled user interface as well, which is entirely dependent on external interfaces for its operation.

## Integration Testing

Once deployed, a series of general integration tests should be executed to validate expected functionality. Integration tests ultimately check that the contracts implemented have not changed. That said, if you are waiting for this integration step to confirm the expected interface contracts implemented in code, you have probably waited too long. There are 2 ways to ensure that this simply a validation step and mitigate the potential risk of delay:

1. Use a contract testing framework that validates consumer contracts through a shared pool of contract tests defined by both the contract producer and consumer. PACT is a common testing framework for this type of quality control. Pros: This will catch contract issues quickly. Cons: It does not address the underlying issue that contracts are drifitng, if indeed they are drifting. It simply surfaces the fact.
2. Define a registry of your interfaces that reference a canonical registry of entities within your domain ontology. Force all inputs to your service to map to the interface specification. Two example approaches to defining this kind of canonical ontology are JSON-Schema or Google RPC with Protobufs. For REST APIs it is recommended to use JSON-schema and build the APIs for reference using OpenAPI (Swagger). This approach allows the API to also be documented and made easily available for reference even before the coding is complete.

This project will utilize option 2 with an "API first" approach that defines the interfaces long before code is written.

## UI Testing

In general, UI testing is a brittle endeavor. Large suites of automated UI tests tend to require a great deal of maintenance. This overhead can be minimized through the use of frameworks that reduce repeat code and define common flows. Ultimately, the idea is that if you need to change 100 tests because one business area changed, you should be able to do that in one place and not in 100 individual tests. A framework should be chosen that allows UI automation against a mobile hybrid progressive web application. Options include:

* Cypress
* Selenium


# Performance

## Client

As a mobile first application, performance on the client will be a key factor of user engagement. When users interact with mobile application that do not perform as expected, they simply delete them. As such, it will be imperative to understand the possible performance bottlenecks and failure scenarios. As such, usage modeling for the following should be defined:

* Application service failure impact on the mobile device
* Mobile cell reception low
* Device power variance (low battery)

Various strategies to mitigate the above should be considered; however, one common one recommended is to have a local cache to fallback on for common data that doesn't change frequently.

## Service

At a service level, the below solution recommends a serverless function based approach. As such it will be necessary to understand the following impacts:

* Cold start - this may not be an issue depending on whether or not the functions operates within a VPC.
* Endurance - how well does a consistent load perform
* Failure - What is the limit of this infrastructure, at what point do we fail
* Cross cloud communication - As the solution section will explain, some of our system will be in AWS and some in Google Cloud. We need to ensure there isn't a significant performance issue with this approach.

All of the above are measured relative to the following baseline requirements.

### Response Time

All services must respond to requests within 250ms at the most

### Expected Workload

It is expected that the overall workload possible is only limited by the functional infrastructure (Lambda); however, lets set a reasonable and conservative starting baseline of 1000 requests per minute.

### Data Volume

As there is no baseline to speak of, the data volume will need to be measured during the pilot release and extrapolated. The primary data itself is text based which will scale nicely with the existing MongoDB instance. A larger concern is the requirements around image management. Lets assume that in the first year of operations there are 5000 users who sign up for the service and each user uploads 5 images on average at 100mb each. The solution should ultimately scale for approximately 2.5 terabytes of data.

The image requirements can be managed by using an S3 based solution to start and ultimately utilizing an archive system such as AWS Glacier as data becomes stale.

# Security

This application requests two forms of PII data and stores one of them:

* Mailing address (stored)
* Credit card or Apple Pay (not stored)

The mailing address data should be secured through transit (https) and only available through an authenticated request. Encryption of this data is not currently required.
The credit card data should never be stored and never directly handled. There are various tokenization systems available to allow for this type of interaction. This project recommends Stripe.

[next](https://github.com/theBoEffect/mmv-architecture-demo/wiki/4-Solution)
