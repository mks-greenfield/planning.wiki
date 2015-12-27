Data for Twitter trends in US Cities is currently being stored on a Mongolab instance. This is updated daily using a cron job on EC2. I have made a user called alice that you can use. Note that alice is read-only. 

Each object looks like this:

```
{ "_id" : ObjectId("567f28d95744203559388185"), 
"trend_name" : "#WizNets", "tweet_volume" : null, 
"location_name" : "Philadelphia", "state" : "Pennsylvania", "woeid" : 2471217, 
"url" : "http://twitter.com/search?q=%23WizNets", 
"created_at" : ISODate("2015-12-26T23:51:13Z"), 
"updated_at" : ISODate("2015-12-26T23:55:05.632Z"), "__v" : 0 }
```

- Logging into Mongolab via shell: `mongo ds035503.mongolab.com:35503/mks-greenfield -u alice -p 123`
- `show tables;`
- General stats (not very helpful): `db.ustowntrends.stats()`
- `db.ustowntrends.count();`
- By first inserted: `db.ustowntrends.findOne();`
- `db.ustowntrends.find({"location_name" : "Austin"}).count()`
- By last inserted: `db.ustowntrends.find({"trend_name" : "#RoyaltyQA"}).sort({$natural: -1}).limit(1);`

####Characteristics of the data

- Not all trends have a 'state' parameter (I added that in a few days after starting to add data, so most trends should have it, but not all)
- Not all trends have a tweet volume. In fact, a large portion of them do not appear to have this-- for some reason Twitter doesn't always return this most of the time.

```
db.ustowntrends.find({"tweet_volume" : null}).count()
3757
```

create some sort of visualization that has to do with cities in the us, their trends (up to 50) and trends over time

-- look at popular trends over time over geographic location
-- each trend is a link that you can click on to see tweets related to the trend

Over time, what are the popular trends in the united states? 

Popular: by number of cities trending topic
Popular: by tweet volume (not all topics have tweet volume, so not sure how good this one will be)

### User stories based off this data

### Searching or selecting 1 trend from a drop down

- As a User I want to search for a **trend** using Angular's search feature and it will search from an availble trend list.
- As a User, I want to select a **trend** from an available trend list.

### Searching or selecting 1 City from a drop down

- As a User I want to search for a **city** using Angular's search feature and it will search from an availble trend list.
- As a User, I want to select a **city** from an available trend list.

### Displaying data for 1 trend

- As a User, for a trend I select I want to see which cities had that trend for the last <x> days.
- As a User, for a trend I select I want to see the tweet volume (if applicable) of that trend for the last <x> days.




