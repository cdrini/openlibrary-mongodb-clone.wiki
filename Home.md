DRAFT! Some of these flat out won't work (or won't work correctly). The DB schema is also inconsistent with what's in the rest of the repo (for now).


## `find` examples

- Works by an author:
```js
db.getCollection('things')
.find({"type.key":"/type/work", "authors.author.key": "/authors/OL2621846A"})
```

- Orphaned editions
```js
db.getCollection('things')
.find({"type.key":"/type/edition", "works.key": {$exists: false}})
// .count() // Get the count of such editions (SLOW)
```

Note: You might be tempted to do something like `"works": {$size: 0}`, but since `"works.key"` is indexed, the above query is *much* faster, whereas the latter requires scanning all items in the collection (`COLLSCAN` in mongodb lingo)

## `aggregate` examples

- Works missing editions
```js
db.getCollection('works_view').aggregate([
    {$lookup: {from: 'editions_view', localField: 'key', foreignField: 'works.key', as:'editions'}},
    {$match: {editions: {$size: 0}}},
//    {$out: "tmp"} // Store such works in the collection `tmp` (SLOW: ~1hr)
//    {$group: {_id: null, count: {$sum: 1}}} // This gets the total number of such works (SLOW: ~1hr)
])
```

- Authors with no works
```js
db.getCollection('authors_view').aggregate([
    {$lookup: {from: 'works_view', localField: 'key', foreignField: 'authors.author.key', as:'works'}},
    {$match: {works: {$size: 0}}},
//    {$out: "tmp"} // Store such authors in the collection `tmp` (ERRORS (TODO))
//    {$group: {_id: null, count: {$sum: 1}}} // This gets the total number of such authors (ERRORS (TODO))
])
```
  - PROBLEM: Doesn't handle malformatted authors fields (ex: `"authors": [{"key": "/authors/OL1920834A"}]`)
  - PROBLEM: This aggregation builds an array of all the works; the array then gets too large to be stored in mongo (which is why it errors)

- Investigate type of `description` field
```js
db.getCollection('editions_view')
.aggregate([
//     {$limit: 10}, // Useful for testing a query
    {$group: {_id: {$type: "$description"}, count: {$sum: 1}}}
])// ~130s
```

## Misc
- Creating the views for each type
```js
db.createView("authors_view", "things", [{"$match": {"type.key": "/type/author"}}]);
db.createView("works_view", "things", [{"$match": {"type.key": "/type/work"}}]);
db.createView("editions_view", "things", [{"$match": {"type.key": "/type/edition"}}]);
```

- Creating multiple indices simultaneously ( https://docs.mongodb.com/v3.6/reference/command/createIndexes/ )
```js
db.runCommand(
  {
    createIndexes: 'editions',
    indexes: [
      { key: { key: 1 }, name: 'key', unique: true },
      { key: { isbn_10: 1 }, name: 'isbn_10'},
      { key: { isbn_13: 1 }, name: 'isbn_13'}
    ]
  }
)
```