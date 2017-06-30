

|public static functions||
|---|---|
|`string GetHistoryPath()`|Returns the path where the targetHistory.json file is stored|
|`string ReadFromHistory()`|Returns the whole text of the targetHistory.json file|
|`void WriteToHistory(TargetContainer tc)`||
|`void ClearHistory()`|Resets the History to an empty list|
|`TargetContainer GetTargetContainer()`|returns an Object of MarkerContainer that contains all Targets in the current targetHistory.json file|
|`void AddTarget(string targetName, string targetText)`|Deletes the previous Target with the same name if it exists and then adds the new Target to the History|
|`List<Target> GetTargetList()`|Returns a List with all Targets that are currently stored in the targetHistory.json file|
|`Target GetTarget(string targetName)`|Searches for a Target in the targetHistory.json file that has the same name as targetName <br>if such a Target exists, return it|
|`bool Exists(string targetName)`|returns true if a Target with the same name already exists|
|`Target GetLastTarget()`|returns the most recently scanned Target|
|`void DeleteTarget(string targetName)`|deletes the Target from the history|