## Node.js
To start developing with this theme you're going to need to install Node.js - just [download the installer](https://nodejs.org/en/download/) and install it.

***

The theme was programmed using two wonderful technologies - [Sass](http://sass-lang.com/) for the styles and [Jade](http://jade-lang.com/) to generate HTML files. As well as [Gulp](http://gulpjs.com/) to help manage those technologies. Gulp is also used to help optimise your resources for the production purpose.

### Sass
> Sass is the most mature, stable, and powerful professional grade CSS extension language in the world.

Writing styles with Sass is a pure pleasure. We've structured React's components to make them easily accessible and editable. The main file is `react.scss`, which contains `@import`s from all of the components, like common styles, buttons, modals, etc.

#### Bourbon
> A simple and lightweight mixin library for Sass.

This library provides a ton of awesome mixins, like prefixes for various properties, which really simplify cross-browser development. Make sure you have a look at [Bourbon docs](http://bourbon.io/docs/) to understand how much this library really does in terms of simplifying styles building.

#### Colors
The color variables are defined in `_constant-colors.scss` file. The reason for its name is that we also include skin file with colors, which are not constant per page. We've also included `_materialize-color.scss` to access the `color('name', 'shade')` function, which is provided by Materialize's source and allows you to easily use the [Material design palette](materializecss.com/color.html#palette).

#### Media query ranges
You can define your own media query ranges for small, middle and large displays. The variables are defined in `_media-query-ranges.scss`.

#### Skin files
In the `skins/` directory you will find customized skins, which customise some of the elements. Since we didn't want to make theme customisation overly complicated, there are only a few predefined things in those files. Although some skins do require a huge addition of the code, e.g. `_ring-*.scss` skins. Feel free to add any overwrites for the default styles in those files.

### Jade
This template engine runs on Node.js and allows you to be very flexible with your HTML layouts. The main file which serves as a skeleton for the page versions is `base.jade`. If you look around, you'll see how it includes various sections and layout components - header and footer, as well as defines the blocks that will be customised in the skin files.

Skins require the `extends base` declaration, in order to actually extend our skeleton. After that you simply define the blocks you need, e.g. the `block title`, which will contain the site title.

The `block vars` contains the body class declaration and the form type (human or classic), after which you have the `block hero` for the first section of the web-site and optional `block skin-script` to include any JavaScript files your skin requires.

### Package managers

#### npm
[npm](https://www.npmjs.com/) is a famous package manager on top of Node.js. Of course, you're going to need [Node.js](https://nodejs.org/en/) installed as well. Fortunately, it's relatively simple to do that, as you have to [download the installer](https://nodejs.org/en/download/) and run it. We've used this to define our dev dependencies, those we need in development process. You can see them in `package.json`.

Run `npm install` to install all of the dev dependencies.

#### Bower
[Bower](http://bower.io/) is another package manager and we've used it to define our non-dev dependencies. Those that are required for the theme to function. The dependencies are listed in `bower.json`.

Run `bower install` to install all of dependencies.

#### Composer
[Composer](https://getcomposer.org) is used to fetch [PHPMailer](https://github.com/PHPMailer/PHPMailer). Feel free to add any PHP dependecies via this package manager.

### Gulp
Gulp does so many things. First, it allows us to compile our source code into usable assets. Secondly, it optimises those assets for the production. All of the commands and configurations are located in `gulpfile.js`.

#### Gulp installation
Gulp is installed via npm.

Following the [Getting started with Gulp](https://github.com/gulpjs/gulp/blob/master/docs/getting-started.md) guide, run `npm rm --global gulp` to remove any previous versions. Then run `npm install --global gulp-cli` to install it globally or `npm install --save-dev gulp` to install it as a dev dependency of the project. 

It also ensures you're not going to have any conflicts with the previous version of Gulp.

#### Plugins
There's a number of plugins Gulp uses to run the required tasks, you can see those on the first lines of `gulpfile.js` as well as in `package.json` under `devDependencies`.

#### Tasks
The tasks themselves are pretty self-explanatory, we've also made sure to comment the file properly. There are:
- `gulp sass` to build `react.css` from `react.scss`, as well as compile `linea.css` from `linea.scss`, using source maps.
- `gulp build:css` to create `build.min.css`, which is optimised with cssnano and css-mqpacker. The file is placed in `assets/build/` directory. **Note**: This command depends on `gulp sass`, run it first.
- `gulp jade` to build the html files. You need to specify which files you want to compile. This task also beautifies the html, making it more readable and easier to modify
- `gulp watch` that watches for the changes in your scss files, as well as jade files and runs appropriate commands (`sass` and `jade`) accordingly
- `gulp build:scripts` to create `build.min.js`, consisted of the majority of JavaScript files. The file is placed in `assets/build/` directory.
- `gulp minify-skin-scripts` minifies the scripts in `assets/js/skins/` and places them in `assets/js/skins/min/` directory
- `gulp imagemin` to optimise the images found in `assets/images/` directory
