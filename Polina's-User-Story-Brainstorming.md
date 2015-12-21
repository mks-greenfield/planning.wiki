## Polina's User Story Brainstorming

- Endpoint: `GET trends/place`
- https://dev.twitter.com/rest/reference/get/trends/place

#### What this endpoint can do:

- The tweet volume (as a number) for the last 24 hours is also returned for every trend.
- Returns the top 50 trending topics for a specific WOEID, if trending information is available for it.
- This information is cached for 5 minutes.

#### What other endpoints can our group use that will benefit from storing `GET trends/place` data:
- Use Twitter [Search API](https://dev.twitter.com/rest/public/search) to query based on stored hashtag and location data

####As a User
- I want to type in a region of the world and see a list of top 50 trending hashtags for that region.
- I want to see the top 50 hashtags of a region grouped by category
- I want to see daily tweet volume by some category
- I want to see daily tweet volume by trending hashtag
- I want to see daily tweet volume by region of the world
- I want to be able to toggle between two layouts (example, grid vs list)
- I want to be able to filter by some criteria

####As a Developer
- I want a daily cron job that pings `GET trends/place` and stores the top 50 daily hashtags and their daily tweet volume for the following parts of the world:
  - North America
  - South/Central America
  - Europe
  - Africa
  - Middle East
  - South Asia
  - East Asia
- I want to group the daily 50 hashtags into predefined categories that I choose.
- I want to expose an Express API for Angular to interact with the stored 50 hashtags

###Extra Credit/Ambitious User Stories

####As a User
- I want to click on one of the hashtags and see a real time stream of tweets coming in with that hashtag

####As a developer
- My Angular component will support dynamic charts/real time data streaming.
- I will utilize Twitter's Public Streaming APIs