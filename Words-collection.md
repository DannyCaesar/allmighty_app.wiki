##### Back to [[Database]]

# Words Collection

## Name 
```words```

## Location
```test_db```

## Structure
```JavaScript
{
  "_id": ObjectId(""),
  "user": ObjectId(""), // the id of user
  "english": "string",
  "german": "string",
  "russian": "string",
  "dateAdd": "string",
  "important": false,
  "comment": "string",
  "forms": [], 
  "groups": [] // currently not an array but string or an object
}
```

## CRUD
```db.words.find({})``` - show all list of words
