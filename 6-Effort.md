# Epics and Rough Estimates

>In this section I am illustrating how the design sketch can be broken down into high level epics. I've organized the epics by domain.

## MVP V1

Total Effort: 16 weeks of man hours with opportunities for concurrent work

* Card Management - Estimated Duration: 6.5 weeks
    * (4w) UI Components
    * (2d) Card definitions
    * (1w) Card process workflow
    * (2d) Catalogs
    * {1w) Payment
    * (2d) Featured card algorithms
    * (1d) Search functionality (includes cross collection results)
* Card Fulfillment - Estimated Duration: 4 weeks
    * (2w) UI Components
    * (2d) LOB.com (third party integration) template creation
    * (1w) Sending cards
    * (1w) Mapping lob.com and stripe.com events to manage internal status
* Registry - Estimated Duration: 3 weeks
    * (2w) UI Components
    * (2d) Profile Management
    * (2d) Address Book
    * (1d) Address Validation via LOB.com
* Elected Representative Lookup - Estimated Duration: 3 Days
* Content Service - Estimated Duration: 2 weeks
    * Utilize open source V3 Service: [UE Content Service](https://github.com/UnitedEffects/UE-Content_Srvc/tree/v3)
    * (2w) UI Components

## MMV V2

Total Effort: 16 weeks of man hours with opportunities for concurrent work

* Service Eventing - Estimated Duration: 6 weeks
    * (3w) Select an Eventing Technology and implement
    * (3w) Modify all services to publish and consume events
* Implement Gateway Auth - Estimated Duration: 1 week
    * Assumes UE Auth now supports this functionality
    * Alter all services to authenticate JWT tokens
* Analytics Service - Estimated Duration: 9 weeks
    * (1w) Define event models for each service to publish
    * (2w) Define how each type of data is modeled for easy relational queries
    * (2d) Define an API - REST or GraphQL
    * (2w) Create the Analytics Service
    * (1w) Create a consuming function capable of writing
    * (2w) Create new UI screens for the data


# MVP Working Demo

>Since this project exists, I wanted to share how these domains were implemented. The following are URLs to the various domain APIs, each an interface to a service wrapped as a Lambda function in AWS. A live demonstration of the Mobile UI will be part of the overview of this documentation. Once this product is released to market, this section will be updated link to the actual application.

* [Card Management](https://postcardqa.mailmyvoice.com)
* [Card Fulfillment](https://mailerqa.mailmyvoice.com)
* [Registry](https://registryqa.mailmyvoice.com)
* [Elected Representative Lookup](https://civicqa.mailmyvoice.com)
* [Content Service](https://contentqa.mailmyvoice.com)


[next](https://github.com/theBoEffect/mmv-architecture-demo/wiki/7-References)