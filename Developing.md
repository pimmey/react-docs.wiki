### Node.js
To start developing with this theme you're going to need to install Node.js - just [download the installer](https://nodejs.org/en/download/) and install it.

### Bower
If you're starting fresh, you're going to need to [install Bower](http://bower.io/#install-bower), which is a package manager for theme's dependency packages. That is being accomplished via npm, which comes together with Node.js:
```
npm install -g bower
```

### Fetching the dependencies
You need to fetch all the dependencies defined in `package.json` as well as `bower.json`, by running these commands:
```
npm install
bower install
```

### Using Gulp commands
After all of the dependencies are downloaded in their directories – `node_modules` and `bower_components`, you can start using [Gulp commands](https://github.com/pimmey/react-docs#gulp).


