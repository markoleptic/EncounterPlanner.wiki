### EncounterPlannerAPI.GetExternalTextAsString() → string

Returns the current external text as a string including newlines. The text is set on encounter start by sending an addon message to all raid members with the leader's external text from their "Designated External Plan" for the current boss. The text will be the same for all raid members with Encounter Planner installed.

### EncounterPlannerAPI.GetExternalTextAsTable() → table<integer, table<integer, string>>

Returns the current external text in a table format, where each word from each line is an entry in the table (table[RowNumber][WordNumber]). The text is set on encounter start by sending an addon message to all raid members with the leader's external text from their "Designated External Plan" for the current boss. The text will be the same for all raid members with Encounter Planner installed.

