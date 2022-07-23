# Errors
## No input or output file specified.

This one is kind of self explanatory, just make sure the input / output directory is specified in the suzuconfig.json file or in the command line by putting in --input (path) and --output (path) perspectively. (***I think it does require a relative path but I'm not sure***)

## Could not read file
The file inputted had fs throw an error when converting it to a string, making it so the  command line will warn you about it. If this happens try putting some code in it, or something, I haven't ran into it yet.

## Invalid syntax
The only time this is thrown is if you forgot a semicolon at the of a line excluding lines that include for, while, if, }, is only \r (Checking if the line has nothing),
//, {, or ends with ","

## No value specified for int.
If the code doesnt see a defined value for an integer variable, due to how I store variables I have to throw an error since if it returns undefined when I get variable handling in it might cause a problem.

## No token specified.
This is thrown if you forget a discord token for a bot.

## Username, auth, host, and version are required
I think this one is self explanitory, if you forget those when creating a mineflayer bot it throws an error because to log into a account you need it.

## Width and height are required
When creating a window it requires a specified width and height to create the window at.

###This is the end.