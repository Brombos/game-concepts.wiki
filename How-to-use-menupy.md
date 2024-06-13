# How to install and import
1. First install get the menupy module. (Explained [here](https://github.com/Brombos/game-concepts/wiki/How-to-use-this-library)) 
2. Next import the module like this `from menus import menupy`
# Setup a menu
1. `MENUNAME = menupy.menu()`
2. `MENUNAME.init()`

# Classes and Functions
## Use button
`menupy.use_button(BUTTON CLASS)`
Executes the provided button's bound code

## Menu class
`EXAMPLENAME = menupy.menu()`
### Menu Functions
* `EXAMPLENAME.init()`
Initializes the menu class (Use when the button list has been set otherwise it will output an error)
* `EXAMPLENAME.moveselection_up()`
Scrolls the button list selector up
* `EXAMPLENAME.moveselection_down()`
Scrolls the button list selector down
* `EXAMPLENAME.click()` 
Executes the selected button's bound code