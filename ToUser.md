The `touser` variable allows you to address a viewer in the response, entered as first parameter of the command.

Usage Example:
```
!command add hug ${sender} hugs ${touser}!
```
Result when used by SilicDev:
* !hug
```
SilicDev hugs SilicDev!
```
* !hug TwitchDev
```
SilicDev hugs TwitchDev!
```