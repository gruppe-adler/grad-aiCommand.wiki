Add the class `CfgGradAICommand` to your `description.ext` and set any of these attributes to configure the module:

## General Settings
Set these attributes directly in `CfgGradAICommand`:

Attribute                 | Default Value | Explanation
--------------------------|---------------|------------------------------------------------
canReceiveCommandsDefault | 1             | Can everyone give commands by default? (1/0)
canGiveCommandsDefault    | 1             | Can every AI receive commands by default? (1/0)

## Example:

```sqf
class CfgGradAICommand {
    canReceiveCommandsDefault = 1;
    canGiveCommandsDefault = 1;
};
```

## Next Page
Alright, configuration complete. Let's take a look at how to actually use it.

[![](http://i.imgur.com/G0ZmvsF.png)](Usage)
