# General

## `GetExternalTextAsString`

Retrieve the synced external text as a string. The text is set on encounter start by sending an addon message to all raid members with the leader's external text from their "Designated External Plan" for the current boss. The text will be the same for all raid members with Encounter Planner installed.

### Parameters

None

### Returns

The current external text as a string, including newlines and spaces.

### Usage

```
local text = EncounterPlannerAPI.GetExternalTextAsString()
```

## `GetExternalTextAsTable`

Retrieve the synced external text as a table. The text is set on encounter start by sending an addon message to all raid members with the leader's external text from their "Designated External Plan" for the current boss. The text will be the same for all raid members with Encounter Planner installed.

### Parameters

None

### Returns

The current external text in a table format, where each word from each line is an entry in the table (table[RowNumber][WordNumber]).

### Usage

```
local textTable = EncounterPlannerAPI.GetExternalTextAsTable()
```

# Callbacks

## Available Callback Names and Signatures

| Callback Name        | Signature                        | Description                                                                                                       |
| -------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `ExternalTextSynced` | `function(callbackName: string)` | Executed after receiving external text from the group leader, or after sending external text if the group leader. |

## `RegisterCallback`

Registers a callback function for the given callback name. Throws an error if parameters are invalid.

### Parameters

| Name               | Type                                      | Description                                                          |
| ------------------ | ----------------------------------------- | -------------------------------------------------------------------- |
| `callbackName`     | `string`                                  | The name of the callback to register. Must be a valid callback name. |
| `target`           | `table`                                   | The object to associate the callback with.                           |
| `callbackFunction` | `string` or `function(callbackName, ...)` | Either a method name on `target` or a direct function to be called.  |

### Returns

Nil

### Usage

```
local myCallbackObject = {}
myCallbackObject.HandleExternalTextSynced = function(callbackName, ...) end
EncounterPlannerAPI.RegisterCallback("ExternalTextSynced", myCallbackObject, "HandleExternalTextSynced")
```

## `UnregisterCallback`

Unregisters a previously registered callback.

### Parameters

| Name           | Type           | Description                                  |
| -------------- | -------------- | -------------------------------------------- |
| `callbackName` | `CallbackName` | The name of the callback to unregister.      |
| `target`       | `table`        | The object the callback was registered with. |

### Returns

Nil

### Usage

```
EncounterPlannerAPI.UnregisterCallback("ExternalTextSynced", myCallbackObject)
```
