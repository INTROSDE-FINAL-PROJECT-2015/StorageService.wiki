Base URI https://damp-spire-46715.herokuapp.com/sdelab/

### REST endpoints:

**GET internal/people/simplepeople**

Returns a list of basic information about all users
 
+ **Success:** 200
+ **Error:** 204

Response Body:

```json
[
  {
    "idPerson": 1,
    "firstname": "Andrea",
    "lastname": "galloni",
    "birthday": 725670000000
  },
  {
    "idPerson": 2,
    "firstname": "Edoardo",
    "lastname": "galloni",
    "birthday": 520732800000
  },
  {
    "idPerson": 3,
    "firstname": "Guido",
    "lastname": "galloni",
    "birthday": -488332800000
  },
  {
    "idPerson": 4,
    "firstname": "Giacomo",
    "lastname": "Mene",
    "birthday": 771379200000
  }
]
```

**GET /internal/people/{personId}**

Returns all the information about a specific user
 
+ **Success:** 200
+ **Error:** 204

```json
{
  "idPerson": 1,
  "firstname": "Andrea",
  "lastname": "galloni",
  "birthday": 725670000000,
  "dailyGoals": [
    {
      "idGoal": 4,
      "idPerson": 1,
      "question": "Did You Run?",
      "value": null
    },
    {
      "idGoal": 5,
      "idPerson": 1,
      "question": "Did You eat Vegetables?",
      "value": null
    }
  ],
  "goals": [
    {
      "idPerson": 1,
      "idGoal": 1,
      "operator": "lt",
      "value": "77",
      "reachDate": "F",
      "idMeasureDefinition": 2,
      "measureDefinition": {
        "idMeasureDefinition": 2,
        "measureType": "weight",
        "measureValueType": "double"
      }
    },
  ],
  "currentHealth": [
    {
      "dateRegistered": 1454976000000,
      "measureDefinition": {
        "idMeasureDefinition": 1,
        "measureType": "height",
        "measureValueType": "integer"
      },
      "measureType": "height",
      "measureValue": "177",
      "measureValueType": "integer"
    },
    {
      "dateRegistered": 1454976000000,
      "measureDefinition": {
        "idMeasureDefinition": 2,
        "measureType": "weight",
        "measureValueType": "double"
      },
      "measureType": "weight",
      "measureValue": "78",
      "measureValueType": "double"
    }
  ],
  "measure": [
    {
      "idMeasureHistory": 1,
      "measureValue": "176",
      "dateRegistered": 802915200000,
      "measureDefinition": {
        "idMeasureDefinition": 1,
        "measureType": "height",
        "measureValueType": "integer"
      }
    },
    {
      "idMeasureHistory": 2,
      "measureValue": "177",
      "dateRegistered": 834537600000,
      "measureDefinition": {
        "idMeasureDefinition": 1,
        "measureType": "height",
        "measureValueType": "integer"
      }
    }
  ]
}
```

**GET /internal/people/{personId}/measure/{measureType}**

Returns all the history about one specific measurement

+ **Success:** 200
+ **Error:** 204
Response Body:

```json
[
  {
    "idMeasureHistory": 1,
    "measureValue": "55",
    "dateRegistered": 802915200000,
    "measureDefinition": {
      "idMeasureDefinition": 1,
      "measureType": "height",
      "measureValueType": "integer"
    }
  },
  {
    "idMeasureHistory": 2,
    "measureValue": "110",
    "dateRegistered": 834537600000,
    "measureDefinition": {
      "idMeasureDefinition": 1,
      "measureType": "height",
      "measureValueType": "integer"
    }
  },
  {
    "idMeasureHistory": 3,
    "measureValue": "140",
    "dateRegistered": 866073600000,
    "measureDefinition": {
      "idMeasureDefinition": 1,
      "measureType": "height",
      "measureValueType": "integer"
    }
  },
  {
    "idMeasureHistory": 40,
    "measureValue": "177",
    "dateRegistered": 1454976000000,
    "measureDefinition": {
      "idMeasureDefinition": 1,
      "measureType": "height",
      "measureValueType": "integer"
    }
  }
]
```

**GET /internal/people/{idPerson}/goals**

Returns all goals of a specific user

+ **Success:** 200
+ **Error:** 204

Response Body:

```json
[
  {
    "idPerson": 1,
    "idGoal": 1,
    "operator": "lt",
    "value": "77",
    "reachDate": "F",
    "idMeasureDefinition": 2,
    "measureDefinition": {
      "idMeasureDefinition": 2,
      "measureType": "weight",
      "measureValueType": "double"
    }
  },
  {
    "idPerson": 1,
    "idGoal": 2,
    "operator": "lt",
    "value": "60",
    "reachDate": "F",
    "idMeasureDefinition": 4,
    "measureDefinition": {
      "idMeasureDefinition": 4,
      "measureType": "hrate",
      "measureValueType": "integer"
    }
  },
  {
    "idPerson": 1,
    "idGoal": 4,
    "operator": "gt",
    "value": "90",
    "reachDate": "F",
    "idMeasureDefinition": 5,
    "measureDefinition": {
      "idMeasureDefinition": 5,
      "measureType": "pressureMax",
      "measureValueType": "integer"
    }
  }
]
```

**GET /internal/people/{idPerson}/dailygoals**

Returns all daily goals of a specific user

+ **Success:** 200
+ **Error:** 204

Response Body:

```json
[
  {
    "idGoal": 4,
    "idPerson": 1,
    "question": "Did You eat Mandarinas ?",
    "value": "F"
  },
  {
    "idGoal": 5,
    "idPerson": 1,
    "question": "Did You eat Bananas ?",
    "value": "F"
  },
  {
    "idGoal": 7,
    "idPerson": 1,
    "question": "Did you run?",
    "value": "F"
  },
  {
    "idGoal": 11,
    "idPerson": 1,
    "question": "Did you play tennis?",
    "value": "F"
  }
]
```


**GET /internal/measuretypes**

returns all detailed measuretypes

+ **Success:** 200
+ **Error:** 500

Response Body:

```json
[
  {
    "idMeasureDefinition": 1,
    "measureType": "height",
    "measureValueType": "integer"
  },
  {
    "idMeasureDefinition": 2,
    "measureType": "weight",
    "measureValueType": "double"
  },
  {
    "idMeasureDefinition": 3,
    "measureType": "bmi",
    "measureValueType": "double"
  },
  {
    "idMeasureDefinition": 4,
    "measureType": "hrate",
    "measureValueType": "integer"
  },
  {
    "idMeasureDefinition": 5,
    "measureType": "pressureMax",
    "measureValueType": "integer"
  },
  {
    "idMeasureDefinition": 6,
    "measureType": "pressureMin",
    "measureValueType": "integer"
  }
]
```

**GET /internal/measuretype/{measureName}**

Given the name of a measure name, returns the complete information about it

+ **Success:** 200
+ **Error:** 204

Response Body:

```
{
  "idMeasureDefinition": 1,
  "measureType": "height",
  "measureValueType": "integer"
}
```

**GET /internal/people/{idPerson}/measure/{measureType}/{mid}**

Returns all information about a specific measurements given the id 
of the person, the name of the measure and the specific id of the measure.

+ **Success:** 200
+ **Error:** 204

Response Body:


```json
{
  "idMeasureHistory": 1,
  "measureValue": "55",
  "dateRegistered": 802915200000,
  "measureDefinition": {
    "idMeasureDefinition": 1,
    "measureType": "height",
    "measureValueType": "integer"
  }
}
```


**POST /internal/people/{idPerson}/goals**
+ **Success:** 200
+ **Error:** 500/400

Request body:

```json
{   "idPerson": 2,
    "operator": "lt",
    "value": "99",
    "reachDate": "F",
    "idMeasureDefinition": 2,
    "measureDefinition": {
      "idMeasureDefinition": 2,
      "measureType": "weight",
      "measureValueType": "double"
    }
}
```

Response Body:

```json
{
  "idPerson": 2,
  "idGoal": 6,
  "operator": "lt",
  "value": "99",
  "reachDate": "F",
  "idMeasureDefinition": 2,
  "measureDefinition": {
    "idMeasureDefinition": 2,
    "measureType": "weight",
    "measureValueType": "double"
  }
}
```

**POST /internal/people/{idPerson}/dailygoals**

+ **Success:** 200
+ **Error:** 400/500

Request body:

```json
{   "idPerson": 2,
    "operator": "lt",
    "value": "99",
    "reachDate": "F",
    "idMeasureDefinition": 2,
    "measureDefinition": {
      "idMeasureDefinition": 2,
      "measureType": "weight",
      "measureValueType": "double"
    }
}
```

Response Body:

```json
{
  "idPerson": 2,
  "idGoal": 6,
  "operator": "lt",
  "value": "99",
  "reachDate": "F",
  "idMeasureDefinition": 2,
  "measureDefinition": {
    "idMeasureDefinition": 2,
    "measureType": "weight",
    "measureValueType": "double"
  }

```

**POST /internal/people/dailygoals**

Get the dailygoal and store it. 
If the id of the gola is provided in the body then it will edit the old one.
If the goal with the id does not exists it acts as a PUT.

+ **Success:** 200
+ **Error:** 400/500

Request body:

```json
{
  "idPerson": 2,
  "question": "Did you run?",
  "value": "F"
}
```

Response Body:

```json
{
  "idGoal": 13,
  "idPerson": 2,
  "question": "Did you run?",
  "value": "F"
}
```

**POST /internal/people/{idPerson}/measure**

Stores or updates the passed measure in the body.

+ **Success:** 200
+ **Error:** 400/500

Request body:

```json
{
  "measureValue": "555555",
  "dateRegistered": 802915200000,
  "measureDefinition": {
    "idMeasureDefinition": 1,
    "measureType": "height",
    "measureValueType": "integer"
  }
}
```

Response Body:

```json
{
  "idMeasureHistory": 41,
  "measureValue": "555555",
  "dateRegistered": 1455058333897,
  "measureDefinition": {
    "idMeasureDefinition": 1,
    "measureType": "height",
    "measureValueType": "integer"
  }
}
```

**DELETE /internal/dailygoal/{dgid}**

Deletes the dailyGoal with the given id

+ **Success:** 204

**DELETE /internal/goal/{gid}**


Deletes the dailyGoal with the given id

+ **Success:** 204

**GET external/song**

Returns an object with song uri and title
 
+ **Success:** 200
+ **Error:** 500

Response Body:

```json
{
  "title": "DEFORM TO FORM A STAR (live in London)",
  "uri": "https://soundcloud.com/steven-wilson/deform"
}
```

**GET external/quote**

Returns a quote with text and author
 
+ **Success:** 200
+ **Error:** 500

Response Body:

```json
{
  "quote": "Whoever best describes the problem, is the one most likely to solve it.  \n",
  "author": "Dan Roam"
}
```