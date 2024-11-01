Keeps track of the proficiency level of each tool and the experience level of the tool's category.
When a tool is used, the tool's proficiency level and the experience value of the category to which it belongs are added.
The title changes when the experience value exceeds the value required for the title.
Tools can be equipment such as weapons and armor, items such as medicines, and maybe even a little naughty tools.

# Create TitleManagerDatabase.

* Right click in the content browser.
* Select `TitleManager` and then `TitleManagerDatabase` to create the asset.
* Open the `TitleManagerDatabase` you created and set the experience, proficiency and title types.

![TitleManagerDatabase](https://github.com/shun126/TitleManager/blob/main//Document/TitleManagerDatabase.png)

# Add TitleManagerComponent.

* Add a `TitleManager` component to the actors for your game, such as `GameMode`, `GameState`, `PlayerState`, etc.
* Set the `TitleManagerDatabase` to the Database of the `TitleManager` component.
* Use the following commands as needed.

![TitleManagerBP](https://github.com/shun126/TitleManager/blob/main//Document/TitleManagerBP.png)
