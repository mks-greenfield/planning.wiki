Express API Design for US City Trend data, using endpoint `/api/us`

#### `/us/states`

- `GET /api/us/states`: returns all states that have trend data.

#### `/us/cities`

- `GET /api/us/cities`: returns all cities that have trend data.
- `GET /api/us/cities?name=<cityname>&q=today`: returns trends and tweet volume for that city for today ordered by tweet volume.
- `GET /api/us/cities?name=<cityname>&q=weeklyvolume`: returns the 10 top trends and tweet volume for that city for the last 7 days ordered by tweet volume.
- `GET /api/us/cities?name=<cityname>&q=weeklytrends`: returns the 10 top trends for that city for the last 7 days ordered by number of days trending.

#### `/us/trends`

- `GET /api/us/trends`: returns all distinct trends in the last 7 days.
- `GET /api/us/trends?name=<trendname>&q=city`: returns which cities had the trend in the last 7 days.
- `GET /api/us/trends?name=<trendname>&q=volume`: returns tweet volume of the trend across all cities in the last 7 days.
