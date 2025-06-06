For more general information, please see [**Dialog**](https://minecraft.wiki/w/Dialog) on McWiki.

# Dialog Types:
There are 5 types of dialogs in Minecraft, but SkNMS only covers 4. 

## Notice:
A dialog screen with a single action button in footer, specified by an action button.   
By default, the exit action (which returns the player back to gameplay) is the same as the action button.

## Confirmation:
A dialog screen with two action buttons in footer, specified by a YES and NO set of action buttons.  
By default, the exit action is the no button.

## Multi Action:
A dialog screen with a scrollable list of action buttons arranged in columns.   
If an exit_action is present, a button for it will appear in the footer, otherwise the footer is not present.   
exit_action is also used for the Escape action.

## Dialog List:
A dialog screen with scrollable list of buttons leading directly to other dialogs, arranged in columns.   
Titles of those buttons will be taken from `external_title` fields of targeted dialogs.   
If `exit_action` is present, a button for it will appear in the footer, otherwise the footer is not present.   
`exit_action` is also used for the Escape action.

## Server Links:
Not covered in SkNMS.

# Dialog Base:
Each dialog has a few entries that are the same between all dialog types

- `title` = Screen title. Should be always visible on screen, no matter the specific type (Can use a string or text component/mini message).
- `external_title` = Name to be used for a button leading to this dialog (for example, on the [pause menu](https://minecraft.wiki/w/Pause_menu)), optional. If not present, title will be used instead. (Can use a string or text component/mini message)