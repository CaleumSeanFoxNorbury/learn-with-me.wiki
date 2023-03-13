# Introduction

Documentation for learning all aspects around the React application for `learn-with-me`.

# Webpack

Webpack allows use to initialise and run our application how we want it too instead of sticking with frameworks default setup. This way, we are able to load our own libraries and loaders and run the application in a way we want too. 

Creating a React application sets our default structures for our application. However by default, react places our `index.html` file within the public folder where its accessible to the public. We are wanting to remove this folder all together as this could be a huge secuirty risks.


### Setting Up Webpack

```
    // todo ...
```

### Installation

To install Webpack into our project, we are wanting to install the dependencies within the `dev` dependencies as we wont be needing this within production, only for local development as our production server will handle our application differently.

`npm i -D webpack webpack-cli wepack-dev-server`

After, our `package.json` file should look similar to below.

```
  "devDependencies": {
    "webpack": "^5.75.0",
    "webpack-cli": "^5.0.1",
    "webpack-dev-server": "^4.11.1"
  }
```

### Setup 

After we have webpack installed, we will need to create a config file within the root of our application where it will store all sttings for running and loading our app the way we want it too.

```
├── src
│  
│   
├── webpack.config.js
```

### Populating Webpack config

```
    // todo ...
```

## References 

FreeCodeCamp https://www.freecodecamp.org/news/learn-webpack-for-react-a36d4cac5060/ [2023]