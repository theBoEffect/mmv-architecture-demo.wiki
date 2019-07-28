# Market Opportunity

The release of Freedom Postcards had a positive initial reception; however, usage and interest leveled off early. From a market perspective, there still seemed to be interest in an automated system to send postcards or messages to elected representatives. The idea of a physical mailing had weight (literally) which people generally believed to be a more impactful way to communicate. With this in mind a new opportunity was defined by first outlining the primary trappings of the initial product strategy:

* There was only a single source of postcards to be shared - the Freedom Postcards team. This created a lot of content creation overhead.
* Despite attempting to appeal to a broad demographic, the content inevitably drifted to reflect the leanings and ideology of the team.
* The branding was confused and people didn't know what to expect from the site in terms of content.

The market opportunity defined from these realizations was that of a Postcard Activism Platform that allowed users, organizations or other institutions to define their own catalogs of postcards complete with customized branding.

## Problems to Solve

* The existing solution did not allow catalogs to be defined, this was a new entity within the system ontology
* The existing solution had created micro-services that referenced each other frequently, degrading performance and increasing risk of lost data from a failure
* The kubernetes infrastructure was expensive
* There wasn't a great way to gather data from the various services
* Need to reach a larger audience with a new platform (mobile)

## Principles

* Testable code and components
* Decoupled and defined interfaces to facilitate async work streams
* Good engineering practices
* Fail fast and pivot as necessary

## Constraints

* Must use existing MongoDB infrastructure for now
* Must be able to operate between Google Cloud and AWS
* Must be able to utilize pay-per-use managed services whenever possible

## Assumptions

* It is assumed the business case for this project is valid - this sketch is not verifying the value opportunity presented
* It is assumed that the services in both Google Cloud and AWS are available and will be referenced through out

[next](https://github.com/theBoEffect/mmv-architecture-demo/wiki/3-Quality)