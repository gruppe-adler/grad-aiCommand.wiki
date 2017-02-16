## grad_aicommand_fnc_setCanReceiveCommands
Sets if a unit can receive commands from players. Effect is global.  

## Syntax
`[unit, canReceive] call grad_aicommand_fnc_setCanReceiveCommands`

Parameter  | Explanation
-----------|---------------------------------------------------
unit       | Object - The unit to set the receive commands ability of.
canReceive | Bool - Can this unit receive commands?

## Example
```sqf
[anAISoldier_1,false] call grad_aicommand_fnc_setCanReceiveCommands;
```
