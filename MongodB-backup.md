- Create following file in following folder `./mongodb-backup/local-production.js`

Add following contents
```
process.env.mongodbURI = 'mongodb://<dbuser>:<dbpassword>@<dbdomain>.mongolab.com:<dbport>/<dbdatabase>'

module.exports = {};
```
- in root folder run cmd : `npm run dbBackup`