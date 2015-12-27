Express API Design for US City Trend data, using endpoint `/api/us`

#### `/us/cities`

- `GET /api/us/cities`: returns all cities that have trend data.
- `GET /api/us/cities?name=<cityname>&q=today`: returns trends and tweet volume for that city for today ordered by tweet volume.
- `GET /api/us/cities?name=<cityname>&q=weeklyvolume`: returns the 10 top trends and tweet volume for that city for the last 7 days ordered by tweet volume.
- `GET /api/us/cities?name=<cityname>&q=weeklytrends`: returns the 10 top trends for that city for the last 7 days ordered by number of days trending.

#### `/us/states`

- `GET /api/us/states`: returns all states that have trend data.
- `GET /api/us/states?name=<statename>&q=today`: returns trends and tweet volume for that state for today ordered by aggregate tweet volume.
- `GET /api/us/states?name=<statename>&q=weeklyvolume`: returns the 10 top trends and tweet volume for that state for the last 7 days ordered by aggregate tweet volume in its cities.
- `GET /api/us/states?name=<statename>&q=weeklytrends`: returns the 10 top trends for that state for the last 7 days ordered by the aggregate number of days trending in its cities.

#### `/us/trends`

- `GET /api/us/trends`: returns all distinct trends in the last 7 days.
- `GET /api/us/trends?name=<trendname>&q=city`: returns which cities had the trend in the last 7 days.
- `GET /api/us/trends?name=<trendname>&q=state`: returns which states had the trend in the last 7 days.
- `GET /api/us/trends?name=<trendname>&q=volume`: returns tweet volume of the trend across all cities in the last 7 days.

#### `/us/country`

- `GET /api/us/country?q=today`: returns top 10 trends today in the U.S. by number of cities having that trend.
- `GET /api/us/country?q=weekly`: returns the top 10 trends in the last week in the U.S. by number of cities having that trend over 7 days.



