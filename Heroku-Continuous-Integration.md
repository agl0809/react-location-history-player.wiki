## Heroku Continuous Integration

### Installation
The [Heroku Command Line Interface](https://devcenter.heroku.com/articles/heroku-cli) is a tool for creating and managing Heroku apps from the command line / shell of various operating systems. It is built with node.js and the code is open source. 

### Create a new app 

Creating a new heroku app using [create-react-app-buildpack](https://github.com/mars/create-react-app-buildpack).

```shell
heroku create $APP_NAME --buildpack https://github.com/mars/create-react-app-buildpack.git
```

### Update the heroku app
Running deploy process. 
```shell
git push heroku master
```

The browser will show the app hosted by Heroku.
```shell
heroku open
```