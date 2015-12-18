### Node and Heroku environment variables

Setting Heroku variables:

```
$ heroku config:set CONSUMER_KEY=sldfjslkdjfs
$ heroku config:set CONSUMER_SECRET=asdfasdfasdfa
$ heroku config:set ACCESS_TOKEN_KEY=woeiruwoeiuroweir
$ heroku config:set ACCESS_TOKEN_SECRET=lsknvolkajsnv
```

Viewing current Heroku variables:

```
$ heroku config
=== mks-trendr Config Vars
ACCESS_TOKEN_KEY:    sldfjslkdjfs
ACCESS_TOKEN_SECRET: sldfjslkdjfs
CONSUMER_KEY:        sldfjslkdjfs
CONSUMER_SECRET:     sldfjslkdjfs
```

Accessing Heroku variables in Node:

```
process.env.CONSUMER_KEY 
process.env.CONSUMER_SECRET
process.env.ACCESS_TOKEN_KEY
process.env.ACCESS_TOKEN_SECRET
```

### Resources

- https://devcenter.heroku.com/articles/config-vars#setting-up-config-vars-for-a-deployed-application