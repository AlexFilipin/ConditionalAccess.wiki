Updating policy sets requires the current policy's ID in the JSON file. 

If you want to use the solution to continue updating policies after the initial deployment, you need to include your Policy IDs in your JSON files. You can get the IDs using e.g. the [Graph Explorer](https://developer.microsoft.com/en-us/graph/graph-explorer) and the following call:

`https://graph.microsoft.com/beta/identity/conditionalAccess/policies`

You can also interactively run the the 'connect' region in the Deploy-Policies.ps1 and utilize the Get-GraphConditionalAccessPolicy function for this.

It is planned to automate this manual work later, if you not only include the ID in your existing JSON files, but replace them completely with the JSONs provided by Graph, this is possible, but you will lose the well known replacements logic.