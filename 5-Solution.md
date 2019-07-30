## Domain and Data Modeling

Generally speaking, you would start by defining a domain model for each ontology domain specified. Domain models ultimately define interface contracts and if required can be used to define rigid canonical definitions. Domain models are not the same thing as data models, but a data model must support the domain defined. Data models are internal to the service and may contain additional properties that only a particular service needs or cares about. It is important that domain models and data models are decoupled, otherwise changes to 1 will necessitate changes to the other and complicate your versioning strategy.

As it happens, the database for this project is MongoDB, which was one of the constraints defined. Because MongoDB is a no-sql document oriented database, the data models will look very similar to the domain models.

There may be a question of how relational queries will be handled with MongoDB, especially within the Card Management Domain. The answer is that the MongoDB Aggregation framework will be utilized. The aggregation framework allows MongoDB to perform data joins and project the results into JSON responses from the DB. It is an extremely powerful framework that allows relational operations to be carried out at the DB itself, much as it would be with a traditional SQL database. This avoids the need for runtime joins, which are costly and generally perform poorly at scale. If the MongoDB constraint did not exist, the Card Management Domain could benefit from a more traditional SQL style database such as PostgresSQL or MS-SQL. That being said, the Aggregation Framework should be able to handle these requirements. For an example of how the aggregation framework can be used, take a look a this open source Comments and Ratings service that utilizes it to map unique targets to user provided comments and ratings while also averaging and projecting those ratings all during runtime: [Comments and Ratings Service](https://github.com/UnitedEffects/UE-CommentsAndRatings)

For the purposes of this sketch, we will define a single aspect of the Card Management Domain and its subsequent data model. The language used for the domain will be JSON-schema draft 4. Because the service in question will use the Mongoose.js ODM the language used will be the Mongoose schema specification as a JS Object.

>In a normal design sketch I would probably model the data in JSON-schema as well so as not to explicitly define a technology. Additionally, because this is a document DB I'm only modeling a single document. If it were a SQL DB I'd likely show the full relational model normalized with foreign key dependencies.

### Saved Postcard Domain Model

```
{
  "properties": {
    "id": {
      "type": "string",
      "description": "unique identifier for the card"
    },
    "created": {
      "type": "string",
      "format": "date-time"
    },
    "creator": {
      "type": "string",
      "description": "userId of the person who created the card"
    },
    "sponsorships": {
      "type": "array",
      "items": {
        "type": "object"
      },
      "description": "if there are sponsorships associated to the card, the show here. Only 1 active at a time"
    },
    "catalogGuid": {
      "type": "string"
    },
    "title": {
      "type": "string",
      "minLength": 3,
      "maxLength": 37,
      "pattern": "^[A-Za-z ]{3,37}$"
    },
    "message": {
      "type": "string",
      "maxLength": 500
    },
    "tone": {
      "type": "string",
      "default": "neutral",
      "enum": [
        "negative",
        "positive",
        "neutral"
      ]
    },
    "labels": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "public": {
      "type": "boolean",
      "default": false
    },
    "expires": {
      "type": "string",
      "format": "date-time"
    },
    "description": {
      "type": "string",
      "minLength": 4,
      "maxLength": 500
    },
    "imageUrl": {
      "type": "string"
    },
    "front": {
      "type": "string"
    },
    "back": {
      "type": "string"
    },
    "mergeVariables": {
      "type": "object"
    },
    "allowCustomTo": {
      "type": "boolean",
      "default": false
    },
    "allowCustomMessage": {
      "type": "boolean",
      "default": false
    },
    "toIdOverride": {
      "type": "string"
    },
    "toNameOverride": {
      "type": "string"
    }
  },
  "additionalProperties": false,
  "required": [
    "catalogGuid",
    "title",
    "message",
    "description"
  ]
}
```

### Saved Postcard Data Model

```
import mongoose from 'mongoose';
import uuid from 'uuidv4';
mongoose.Promise = Promise;
import moment from 'moment';
mongoose.set('useCreateIndex', true);
mongoose.set('useFindAndModify', false);

const savedCard = new mongoose.Schema({
    created: {
        type: Date,
        default: moment().format()
    },
    catalogGuid: {
        type: String,
        required: true
    },
    creator: String,
    title: {
        type: String,
        required: true
    },
    guid: {
        type: String,
        default: uuid,
        unique: true
    },
    message: {
        type: String,
        required: true
    },
    tone: {
        type: String,
        default: 'neutral',
        enum: ['negative', 'positive', 'neutral']
    },
    labels: [String],
    public: {
        type: Boolean,
        default: false
    },
    expires: {
        type: Date,
        expires: 0
    },
    description: {
        type: String,
        required: true
    },
    imageUrl: {
        type: String,
        required: false
    },
    front: String,
    back: String,
    merge_variables: Object,
    allowCustomTo: {
        type: Boolean,
        default: false
    },
    allowCustomMessage: {
        type: Boolean,
        default: false
    },
    to_id_override: {
        type: String,
        required: false
    },
    to_name_override: {
        type: String,
        required: false
    }
});

savedCard.pre('save', function(next) {
    this.increment();
    next();
});

savedCard.pre('update', function( next ) {
    this.update({}, { $inc: { __v: 1 } }, next );
});

savedCard.index({
    title: 'text',
    description: 'text',
    labels: 'text',
    tone: 'text',
    message: 'text',
    to_name_override: 'text'
});

export default mongoose.model('Postcards', savedCard);
```

>Were this a true design sketch to be handed off to developers, each domain and domain entity would be modeled to provide a starting point. Data modeling would also be attempted but with the caviat that the implementing team would take ownership and modify as they require.

## Data Analytics

Lets reiterate the specific data analysis requested:

* How many people purchase any given saved postcard?
* How many of a single postcard are sent from each US region?
* Which representatives receive the most postcards in total?
* Which representatives receive a given postcard and how many of that card did they receive?

This sketch will stay somewhat high-level regarding how to actually bring together cross-domain data to answer the questions listed; however, the strategy will allow any team implementing to accomplish the task. The first thing to realize is that we need data to flow beyond the confines of the domain boundaries. This can be accomplished in one of two ways:

* Synchronous cross-domain orchestrated API calls from a "Backend For Frontend" ([BFF](https://samnewman.io/patterns/architectural/bff/))or other dedicated API
* Asynchronous cross-domain events published, consumed and modeled into read-views with an API for access

Most engineers will read these two options and immediately jump to the second as the correct path and for good reason, it will scale and create a definite path to a much better data aggregation and analytics system in the future. That being said, its always important to build for the project at hand and not over engineer any solution. The latter option has a much higher upfront cost of development than the former and this should be considered as part of an overall ROI discussions regarding the future of the product. In this case, we will assume that the data analysis requirements defined are just the beginning and plan for the larger more scaled out infrastructure.

### Step One: Pick a Message Transport Technology

There are many to choose from:

* Kafka
* AWS Kinesis
* NATS
* Rabbit MQ

And many more. This solution will recommend Kafka or Kinesis because of the architect's familiarity but it is up to the implementing team to make the final decision. Ultimately, the following requirements must be adhered to as guidelines for the implementation:

* I should have the option to publish with or without an acknowledgement depending on my needs
* I should be able to create a connection for both publishing and consuming - requires that the technology have supported libraries
* I should be able to monitor traffic, volume, and overall load
* I should be able to inspect data if required
* I should be able to moderate/manage topics/streams
* It should guarantee at least once delivery
* It should be end-to-end secure

### Step Two: Modify Services to Publish

We are going to be incorporating event consumption and publishing capabilities using a CQRS pattern. The CQRS pattern simply means that there are two seperate paths for reads and writes in the service. In this case, reads happen locally from mongo, but writes will require that the data be published. The high level modification looks like this:

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/WrappedService%2BEvents.png)

One thing to point out is that the event consumer for this service is a separate function. This is necessary because as a Lambda function, the simplest way to trigger and ensure we utilize our business and data access layers is through a Gateway request. Something will need to either be triggered as a function or exist as a service that can consume events in real time. Which option you choose will ultimately come down to the Event layer technology. For the moment, lets assume events can directly trigger a consuming function. It is possible to build this into the service as well, but that adds a level of complexity that may not be required.

Now lets dig a little deeper to understand how this flow works with a [CQRS](https://martinfowler.com/bliki/CQRS.html) pattern. There are two approaches:

* You can use a transaction approach that attempts to both write and publish while rolling back any changes in the event of any error. This can be accomplished using MongoDB version 4+ very easily but it is a more complex implementation. It does however provide a cleaner user experience by not surfacing as many potential eventual consistency issues where data might be published but not written right away.
* You can use a pure CQRS pattern where the service responds with a 2xx as soon as the data is published and attempts but does not guarantee a write. The service then listens to its own events and attempts to heal the data if something went wrong.

In both approaches, you'll notice we are only applying this pattern to the Creates and Updates of the system in order to ensure data is published as events. Reads are directly from the Mongo Database. This is the essence of the CQRS pattern, where reads are a distinctly different path than writes. The result of course is that its possible for your read database to be out of sync from your published data (see the [CAP theorem](https://mwhittaker.github.io/blog/an_illustrated_proof_of_the_cap_theorem/) to understand why this is a limitation). We depend on the idea of eventual consistency to resolve the problem, which means that we create a mechanism for data to flow and eventually be correct.

#### Pure CQRS

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/CQRS.png)

#### Transactional

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/TransactionalCQRS.png)

### Step Three: Define Read Views

For the purposes of addressing the requirements above, a relatively simple architecture pattern can be utilized to move data between domains for relational joins and queries.

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/SimpleRealTimeAnalytics.png)

It is possible that third party data could one day be a part of this platform. In those cases, we would need to have an architectural pattern that would allow for its transformation and inclusion.

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/ComplexRealTimeAnalytics.png)

A state machine is a system that manages state across a number of otherwise asynchronous functions. It allows data to flow as it arrives, transforming and moving into a queryable fashion quickly. It also scales horizontally depending on load with a few caveats around how much data is absorbed into the state machine relative to how much data each internal function manages. AWS actually has a rather simple to use implementation of state machines available through its Lambda Step Function framework: [AWS State Machines](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-creating-lambda-state-machine.html).

## Physical Architecture

### Current MVP Design

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/MMV-MVP.png)

### Next V2

![](https://github.com/theBoEffect/mmv-architecture-demo/blob/master/images/MMV-V2.png)

[next](https://github.com/theBoEffect/mmv-architecture-demo/wiki/6-Effort)