# `ulong` Extensions

## `GetPlayerFromId`

This extension method allows you to get a `PlayerControllerB` object/instance from a clientId. If there is not a valid controller, it will return `null`.

Example Usage:

```cs
ulong clientId = 1;

PlayerControllerB controller = clientId.GetPlayerFromId();
```