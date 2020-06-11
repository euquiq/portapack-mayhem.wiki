# Button Grid View

The **BtnGridView** class in charge of generating and processing the **buttons based menu** is Located at `/firmware/application/ui/ui_btngrid.cpp`. It expects a list of menu_items. As a reference, each Menu item defined as:

```
struct GridItem {
	std::string text;
	ui::Color color;
	const Bitmap* bitmap;
	std::function<void(void)> on_select;
};
```

The BtnGridView Class exposes: 

* The `add_items();` accepting a menu items list of grid Items.
* The number of columns used on the grid with `set_max_rows(int rows)` (default: 3)
* A default highlighted button with `set_highlighted(int_32_t new_value)`
* Returns the number of rows you set with above `int rows();`
* Can clear the whole list with `void clear();`

### Considerations
* The main navigation menues are created in `/firmware/application/ui_navigation.cpp` where you can readily see the instancing of BtGridView class (in .hpp) and the creation of each menu through the add_items() function, setting number of columns, etc. 

* The button grid can paginate: It will show pagination arrows at a the bottom of the screen, if there are more buttons than the space available. 

## Inside ui_btngrid

menu_items 