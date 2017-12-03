# Nodejs
## Use n to install
[https://github.com/tj/n](https://github.com/tj/n)

# MongodDB
[https://www.howtoforge.com/tutorial/install-mongodb-on-ubuntu-16.04/](https://www.howtoforge.com/tutorial/install-mongodb-on-ubuntu-16.04/)

# Public server:
* [https://stackoverflow.com/a/23281417/5178733](https://stackoverflow.com/a/23281417/5178733)
```
sudo apt-get install libcap2-bin
sudo setcap cap_net_bind_service=+ep `readlink -f \`which node\``
```
# Port forwarding:
Enable port forwarding in Router. Check open ports status in below link:
https://www.yougetsignal.com/tools/open-ports/

* https://www.digitalocean.com/community/tutorials/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps


# Node env variables:
* NODE_ENV
* DOMAIN
* SERVER_KEY
* SESSION_SECRET
* process.env.MONGOHQ_URL || process.env.MONGODB_URI
* process.env.FACEBOOK_ID
* process.env.FACEBOOK_SECRET
* process.env.GOOGLE_ID
* process.env.GOOGLE_SECRET
* process.env.MAILER_FROM
* process.env.MAILER_SERVICE_PROVIDER
* process.env.MAILER_EMAIL_ID
* process.env.MAILER_PASSWORD