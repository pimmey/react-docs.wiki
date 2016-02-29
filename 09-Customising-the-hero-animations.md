Feel free to customise any of the hero sections. Most of them allow you to change the colors as well as behaviours and other configurations. 

Besides that, you can customise the `<h1>` title, the styles for those are found in the `src/sass/skins/*.scss` files or the `assets/css/react.css`, if you prefer to work with the compiled version.

Now, let's walk through each and every hero section to see what and how exactly you can customise those.

### Combustion
The configuration files are `assets/js/combustion-*.js`. You can customise the following parameters:
- Background color
- Bloom
- Draw blur
- Red factor
- Blue factor
- Move factor
- Amount of planets

It's recommended not to change anything else besides those variables.

### Fuzzy
Fuzzy doesn't offer a lot of flexibility JavaScript-wise, but you can change the background color by changing the property for `div.hero`.

### Ring
Ring is a pure CSS animation, so you can head over to the `src/sass/skins/_ring-*.scss` files and change the predefined variables - ring colors and background color. The dimensions are set as the default ones, but they are going to be overwritten by JavaScript in order to fit the screen better.

### Tunnel
Tunnel also doesn't offer that much customising. You can only play around with the title.

### Waves
Check out [Sine Waves repository](https://github.com/isuttell/sine-waves) to learn more about how you can customise those. There's plenty of stuff you can change and don't forget about the background color modification via styles.