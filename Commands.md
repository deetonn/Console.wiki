**NOTE**: all commands are labeled by their actual name in Console. So press Ctrl+F to find what you're looking for!

If you cannot be arsed doing that, inside of Console use the "docs" command.

# optedit

This command is used to edit the configuration programatically. 

You can also do this by accessing the config file. (see section "details")

This commands syntax is as follows:
*  <option-name>: The name of the option to edit. (Required, if you cannot find the names, use the `optview` command.)
*  <value>: The value to assign to said setting. (Required)
*    [--create]: If present, this will create a new option. (Optional)

Example usages:
*  `optedit ui.color.username #FF0000` (will set the username on the prompt to red)
*  `optedit ui.color.text #FF0000 --create` (will create a new key for the default text color, and make it red)
*  `optedit ui.options.block false` (will disable the block after input)

