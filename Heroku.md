##### Back to [[Home]]

## Deployment
### Heroku init 
* ``` git add . ```
* ``` git commit -m "Heroku" ```
* ``` heroku create ```
* ``` git push heroku master ```

### Heroku update
* ``` git add . ```
* ``` git commit -m "Heroku" ```
* ``` heroku git:remote -a protected-inlet-19599 ```
* ``` git push heroku master ```

### Heroku MongoDB
* ``` heroku addons:create mongolab ```
* ``` heroku config:get MONGODB_URI ```

## Steps to pre-deployment
* in **package.json** change start to ``"start": "node server/index.js"``
* make sure that **index.html** can load all resources in it
* remove ```build/``` from **.gitignore**
* in **server.config.js** change ```mongo_dictionary_db``` and ```mongo_port``` 