Data for Twitter trends in US Cities is currently being stored on a Mongolab instance. This is updated daily using a cron job on EC2. I have made a user called alice that you can use. Note that alice is read-only. 

- Logging into Mongolab via shell: `mongo ds035503.mongolab.com:35503/mks-greenfield -u alice -p 123`
- `show tables;`
