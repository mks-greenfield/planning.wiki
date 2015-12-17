###Installing Node

- You need NPM. Install using Brew: `brew install node`
- Install Node using `n`. `npm install -g n`, `n stable`
- Override Node installed by Brew: `n stable`
- Uninstall the version of node you installed with brew, `brew uninstall node`

### Set up

- Upon initially cloning/setting up a repo, run `npm install --save`.
- Local installation: `npm install --save underscore`
- Global installation: `npm install -g nodemon`
- To start a server: `node server.js`
- Debugging: [Node inspector](https://github.com/node-inspector/node-inspector), `node-debug server.js`
- Running tests: `npm test`
- Refreshing changes without restarting server: [nodemon](https://github.com/remy/nodemon), `nodemon server.js`