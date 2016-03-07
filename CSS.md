## File Structure

`src` - Place all custom CSS here. If it's for a Jackrabbit Addon, prefix with 'addon-NAMEOFADDON'

`build` - Minified output files

## Basics
* Start with `src/stylesheet.scss` to set up the basics. Here you can set variables to be used throughout the project, and import all other CSS/SCSS files. 
* Be aware that everything has `box-sizing:border-box;` applied to prevent issues with padding affecting widths and heights.
* Separate files as needed. (like `navigation.scss`, `content.scss`, etc)
* Current media query breakpoints are 960,720,and 512. Feel free to add more if necessary. 