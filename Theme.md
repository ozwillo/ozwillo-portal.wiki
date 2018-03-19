## How to integrate an custom theme ?
Web app contain a `variables.css` file with all constantes to define an theme.

To create a new custom theme, just need to modify this file with all constances.

## variables.css
`Variables.css` contain all constantes about colors and images urls.

Path in project: `src/main/resources/css/variables.css`

## How to change the logo ?
`Variables.css` contain `--logo-url` parameter to define logo.

Example:

`--logo-url: url("/img/logo-ozwillo.png");`

## How to change global colors ?
`Variables.css` contain `--primary-color`, `--secondary-color` and `--tertiary-color` parameters to define global colors.

Example:
* `--primary-color: #6f438e;`
* `--secondary-color: #4c2d62;`
* `--tertiary-color: #FFF;`

## And more
* `--bg-content-color`: change background color of each page
* `--button-primary-color`: change color of border and text for all buttons
* `--button-secondary-color`: change background for all buttons
* `--button-tertiary-color`: change background for all buttons when they are actives
* `--footer-color`: change background color of footer
* `--footer-logo-url`: change logo in footer 
* `--nav-color`: change background color of navigation bar
* `--separator-color`: change color for each separator. (Used for tables and lists of items)
