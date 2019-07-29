## Domain and Data Modeling

Generally speaking, you would start by defining a domain model for each ontology domain specified. Domain models ultimately define interface contracts and if required can be used to define rigid canonical definitions. Domain models are not the same thing as Data Models, but a data model must support the domain defined. Data models are internal to the service and may contain additional properties that only a particular service needs or cares about. It is important that Domain models and Data models are decoupled, otherwise changes to 1 will necessitate changes to the other and complicate your versioning strategy.

As it happens, the Database for this project is MongoDB, which was one of the constraints defined. Because MongoDB is a no-sql document oriented database, the Data Models will look very similar to the Domain Models.

There may be a question of how relational queries will be handled with MongoDB, especially within the Card Management Domain. The asnwer is that the MongoDB Aggregation framework will be utilized. The aggregation framework allows MongoDB to perform data joins and project the results into JSON responses from the DB. It is an extremely powerful framework that allows relational operations to be carried out at the DB itself, much as it would be with a traditional SQL database. This avoids the need for runtime joins, which are costly and generally perform poorly at scale. If the MongoDB constraint did not exist, the Card Management Domain could benefit from a more traditional SQL style database such as PostgresSQL or MS-SQL. That being said, the Aggregation Framework should be able to handle these requirements. For an example of how the aggregation framework can be used, take a look a this open source Comments and Ratings service that utilizes it to map unique targets to user provided comments and ratings while also averaging and projecting those ratings all during runtime: [Comments and Ratings Service](https://github.com/UnitedEffects/UE-CommentsAndRatings)

For the purposes of this sketch, we will define a single aspect of the Card Management Domain and its subsequent Data Model. The language used for the domain will be JSON-schema draft 4. Because the service in question will use the Mongoose.js ODM the language used will be the Mongoose schema specification as a JS Object.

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


## User Interface

## Physical Architecture

## Transition Strategy

## Limitations

## Alternatives

[next](https://github.com/theBoEffect/mmv-architecture-demo/wiki/6-Effort)