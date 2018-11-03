Add the class `CfgGradAICommand` to your `description.ext` and set any of these attributes to configure the module:

## General Settings
Set these attributes directly in `CfgGradAICommand`:

Attribute                 | Default Value | Explanation
--------------------------|---------------|------------------------------------------------
canGiveCommandsDefault    | 1             | Can every player give commands by default? (0/1)
canReceiveCommandsDefault | 1             | Can every AI receive commands by default? (0/1)
canUseHighcommandDefault  | 0             | Can every player use the high command mode? (0/1)

## Example:

```sqf
class CfgGradAICommand {
    canReceiveCommandsDefault = 1;
    canGiveCommandsDefault = 1;
    canUseHighcommandDefault = 0;
};
```
