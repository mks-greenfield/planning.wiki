####Contributions in order of difficulty:

- [easy-med] **Angular UI components**: expand current D3.js charts or add more using the Express routes that are available.
- [easy-med] **Express routes**: Expose more Express routes by querying the existing data in Mongolab. 
- [hard] **Add your own cron job/API calls** and populate a new database table in Mongolab. Disregard the current cron job and Mongolab account.
- [pretty hard] The world is your oyster. Use a **completely different API** and take advantage of the current D3.js charts as inspiration for what to do next.

####FYIs

- You will not have access to the Heroku account or AWS instance. You can rely on the AWS instance running throughout the duration of the legacy project to run the cron job. 
- You will have read-only access to the tables in the current Mongolab account. Look at the [article](https://github.com/mks-greenfield/planning/wiki/Using-Trendr's-Mongolab-Data) for using Mongolab for appropriate credentials.
- You do not need to call Twitter API at all if you use the existing Mongolab tables. One of the tables gets updated automatically once every 3 hours.
- You do not need to alter the cron-job repo. Altering it will not change the state of the current cron job, as it is currently pushed to AWS.
- There are no tests :( sigh, such is life. Test the Express routes to see what data is coming in. There may be edge cases associated with availability of data and when the cron job is updating data.




