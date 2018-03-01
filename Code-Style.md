## Code Style

### Installation 
Adding prettier package
```shell
npm install prettier
```

Run the following command in the project directory to install Airbnb eslint
```shell
$ (
  export PKG=eslint-config-airbnb;
  npm info "$PKG@latest" peerDependencies --json | command sed 's/[\{\},]//g ; s/: /@/g' | xargs npm install --save-dev "$PKG@latest"
)
```

Create `.eslintrc.js` in root folder
```javascript
module.exports = {
  'env': {
    'browser': true,
    'jest': true,
    'es6': true,
    'node': true,
  },
  'extends': [
    'airbnb',
    'prettier',
  ],
  'plugins': [
    'prettier',
  ],
  'rules': {
    'prettier/prettier': ['error', {
      'singleQuote': true
    }],
  'react/jsx-filename-extension': [1, { 'extensions': ['.js', '.jsx'] }]
  },
  'parserOptions': {
    'ecmaFeatures': {
      'jsx': true,
    }
  }
}
```


### Usage
Linting code
```shell
node_modules/.bin/eslint ./src
````
Fixing some errors
```shell
node_modules/.bin/eslint --fix ./src
````

### Code Style Guide 
[Airbnb React/JSX Style Guide](https://github.com/airbnb/javascript/tree/master/react)

### Refs
[Formating code automatically - CRA docs](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#formatting-code-automatically)

[displaying lint output in the editor - create-react-app docs](https://github.com/facebook/create-react-app/blob/master/packages/react-scripts/template/README.md#displaying-lint-output-in-the-editor)

[Create React App: Linting all the things](https://groundberry.github.io/development/2017/06/11/create-react-app-linting-all-the-things.html)

[Set up create-react-app with Redux, React Router, Redux Thunk, Prettier, SCSS, Airbnb eslint, Standard stylelint, and CSS modules](https://medium.com/stephenkoo/how-to-set-up-create-react-app-redux-react-router-redux-thunk-prettier-scss-airbnb-eslint-dda0bba5616a)




