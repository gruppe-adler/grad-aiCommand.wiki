Add the class `CfgGradAICommand` to your `description.ext` and set any of these attributes to configure the module:

## General Settings
Set these attributes directly in `CfgGradAICommand`:

Attribute                 | Default Value | Explanation
--------------------------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
canGiveCommandsDefault    | 1             | Can every player give commands by default? (0/1)
canReceiveCommandsDefault | 1             | Can every AI receive commands by default? (0/1)
canUseHighcommandDefault  | 0             | Can every player use the high command mode? (0/1)
onMapOpenend              | ""            | String - Statement that is executed when aiCommand map is openend. In Highcommand mode params 0 and 1 will be the editing unit. Parameters are `[edited unit, editing unit, display, map control]`.
onGroupSelected           | ""            | String - Statement that is executed when a new group is selected. Parameters are `[selected group]`.
onGroupUnselected         | ""            | String - Statement that is executed when a group is unselected. Also gets triggered by selecting a new group. Parameters are `[previously selected group]`.
onWaypointSelected        | ""            | String - Statement that is executed when a waypoint is rightclicked. Parameters are `[waypoint,group]`.
onWaypointCreated         | ""            | String - Statement that is executed when a waypoint is created. Parameters are `[waypoint,group]`.

## Example:

```sqf
class CfgGradAICommand {
    canReceiveCommandsDefault = 1;
    canGiveCommandsDefault = 1;
    canUseHighcommandDefault = 0;

    onMapOpenend = "diag_log _this";
    onGroupSelected = "diag_log _this";
    onGroupUnselected = "diag_log _this";
    onWaypointSelected = "diag_log _this";
    onWaypointCreated = "diag_log _this";
};
```
