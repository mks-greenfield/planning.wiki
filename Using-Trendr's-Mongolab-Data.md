Quick Links:
--------

- Connecting via shell: `mongo ds037165.mongolab.com:37165/mkstrendr -u readonly -p 123`
- Mongolab URI: `mongodb://readonly:123@ds037165.mongolab.com:37165/mkstrendr`

Introduction to data
---------

- There are two tables: `ustowntrends` and `locationtrends`.
- The following API routes are used to add data:

```
https://dev.twitter.com/rest/reference/get/trends/place
https://dev.twitter.com/rest/reference/get/trends/available
https://developer.yahoo.com/geo/geoplanet/guide/api-reference.html#api-place
```

- The `City Trends over Time` and `State Trends` UI features use the `ustowntrends` table.
- The `Top City Trends` pie chart uses the `locationtrends` table.
- The `ustowntrends` table is updated once every 3 hours using a cron job on EC2.
- The `locationtrends` table must be updated manually by going to `http://localhost:5000/populateDatabaseWithCityTrends`. This will ping the Twitter API and the populate this table.

Using the ustowntrends table
--------

Each object looks like this:

```
{ "_id" : ObjectId("567f28d95744203559388185"), 
"trend_name" : "#WizNets", "tweet_volume" : null, 
"location_name" : "Philadelphia", "state" : "Pennsylvania", "woeid" : 2471217, 
"url" : "http://twitter.com/search?q=%23WizNets", 
"created_at" : ISODate("2015-12-26T23:51:13Z"), 
"updated_at" : ISODate("2015-12-26T23:55:05.632Z"), "__v" : 0 }
```

- Logging into Mongolab via shell: `mongo ds037165.mongolab.com:37165/mkstrendr -u readonly -p 123`
- `show tables;`
- General stats (not very helpful): `db.ustowntrends.stats()`
- `db.ustowntrends.count();`
- By first inserted: `db.ustowntrends.findOne();`
- `db.ustowntrends.find({"location_name" : "Austin"}).count()`
- By last inserted: `db.ustowntrends.find({"trend_name" : "#RoyaltyQA"}).sort({$natural: -1}).limit(1);`

####Characteristics of the data

- Not all trends have a 'state' parameter (It was added in a few days after starting to add data, so most trends should have it, but not all)
- Not all trends have a tweet volume. In fact, a large portion of them do not appear to have this-- for some reason Twitter doesn't always return this most of the time.

```
db.ustowntrends.find({"tweet_volume" : null}).count()
3757
```

Using the locationtrends table
--------

Each object looks like this:

````
{
   "_id": {
       "$oid": "56883d56e53547503728006b"
   },
   "location": "San Diego",
   "trend_name": "Happy New Year",
   "tweet_volume": 1339172,
   "created_at": "2016-01-02T21:07:08Z",
   "__v": 0
}
```






