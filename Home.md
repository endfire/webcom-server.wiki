## Webcom's Backend

Webcom's backend implements a RethinkDB ODM. In order to accomplish that, the codebase implements some complex RethinkDB queries that are worth mentioning here. This particular ODM, by default, does not delete entities. It archives them. This can be configurable one day.

#### Entity structure

Objects stored in RethinkDB are flattened objects with each key being either a `relationship` or `attribute`. For example, the following is how a `video` might be stored.

```
{
  name: 'Jurassic Park',
  year: 1993,
  director: {
    id: '20',
    archived: false,
  },
  customers: [
    {
      id: '425',
      archived: false,
    },
    {
      id: '247',
      archived: true,
    },
  ],
}
```

From the above structure, we have immediate insight regarding what the attributes are, what types of relationships are which (i.e. `belongsTo` or `hasMany`) and which relationships are currently pointing to archived entities.

#### A `hasMany -> hasMany` relationship is deleted

If two entities are related to each other through a `hasMany -> hasMany` relationship, the ODM will *splice* the original entity's `id` from the related entity's relationship array. The following query assumes that the database has a `video` table and `customer` table. Videos and customer are related to each other via a `hasMany -> hasMany` relationship. The following query splices the customer with `id` of `1` from all `videos` that were related to that customer via that `hasMany -> hasMany` relationship.

```
r.table('video').getAll(r.args(r.table('customer').get(1).getField('videos')('id')))
 .update({
   customers: r.row('customers').filter(function(customer) {
     return customer('id').ne(1)
   })
 })
```

#### An entity with a `hasMany -> hasMany` relationship is archived

The difference this time, is that the *entity itself* is being archived. This means two things:

1. The ODM will update the entity about to get archived with some metadata, i.e. `meta: { archived: true }`.
2. The ODM will *update* the related entity's relationship corresponding to the archived entity's `id` with an `{ archived: true }`.

Instead of splicing like the query above, this time we set `archived` to `true` for the relationship getting archived.

```
r.table('video').getAll(r.args(r.table('customer').get(1).getField('videos')('id')))
 .update({
   customers: r.row('customers').map(function(customer) {
     return r.branch(customer('id').eq(1), {
       id: customer('id'),
       archived: true,
     }, {
       id: customer('id'),
       archived: false,
     })
   })
 })
```

#### Merging relationships

The ODM merges relationships when sending data back to the client. This is so that the client can easily normalize entity data.

```
r.table('users').get(1)
  .merge(function(user) {
    return r({}).merge(r.args([
      r.branch(user.hasFields('pets'), {
        pets: r.table('animals').getAll(r.args(user('pets').map(function(pet) { return pet('id') }))
          .filter(function(pet) { return r.not(pet('meta')('archived')) })
          .coerceTo('array'),
      }, {}),
      r.branch(user.hasFields('company').and(user('company')('archived')), {
        company: r.table('companies').get(user('company')('id'))
      }, {})
    ]))
  })
```

#### Determining what to append vs. splice

Assume that some entity has a relationship array with ids `['6', '7', '8']`. The client sends a `PATCH` with the ids `['5', '7']`. We need to determine which ids need to be appended and which ids need to be spliced:

```
r(['6', '7', '8']).setUnion(['5', '7']).difference(r(['6', '7', '8'])); // ADD [5]
r(['6', '7', '8']).setUnion(['5', '7']).difference(r(['5', '7'])); // DELETE [6, 8]
```