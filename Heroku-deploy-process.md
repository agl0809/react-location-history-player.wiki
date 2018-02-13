### Installation

[Heroku-cli](https://devcenter.heroku.com/articles/heroku-cli)

The Heroku Command Line Interface (CLI), formerly known as the Heroku Toolbelt, is a tool for creating and managing Heroku apps from the command line / shell of various operating systems. It is built with node.js and the code is open sourced. 

```shell
heroku create $APP_NAME --buildpack https://github.com/mars/create-react-app-buildpack.git
```

### Usage

```shell
heroku create $APP_NAME --buildpack https://github.com/mars/create-react-app-buildpack.git
git push heroku master
heroku open
```

### Links
[create-react-app-buildpack](https://github.com/mars/create-react-app-buildpack)
Deploy React.js web apps generated with create-react-app in Heroku.
