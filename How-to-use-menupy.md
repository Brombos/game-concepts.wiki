# How to install and import
1. First install get the menupy module. (Explained [here](https://github.com/Brombos/game-concepts/wiki/How-to-use-this-library)) 
2. Next import the module like this `from menus import menupy`
# Setup a menu
1. `MENUNAME = menupy.menu()`
2. `MENUNAME.init()`

# Classes and Functions
## Button class
`EXAMPLEBUTTON = menupy.button()`
### Button Functions and Properties
`EXAMPLEBUTTON.name = ""`
The name of the button.

`EXAMPLEBUTTON.bind = ""`
A command it executes when you run a click.

`EXAMPLEBUTTON.selected = False`
A if the button is selected.

## Use button
`menupy.use_button(BUTTON CLASS)`
Executes the provided button's bound code

## Menu class
`EXAMPLEMENU = menupy.menu()`
### Menu Functions and Properties
* `EXAMPLEMENU.init()`
Initializes the menu class (Use when the button list has been set otherwise it will output an error)
* `EXAMPLEMENU.moveselection_up()`
Scrolls the button list selector up
* `EXAMPLEMENU.moveselection_down()`
Scrolls the button list selector down
* `EXAMPLEMENU.click()` 
Executes the selected button's bound code
* `EXAMPLEMENU.buttons = []`
It is list of button variables