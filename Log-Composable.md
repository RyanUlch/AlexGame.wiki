# Log Composable - ```src/composables/logComposable.ts```  
## Initialization:
* Log Composable exposes a global array of log lines that appear within the <EventLog> component. Upon initialization, the array is empty.  
## State:  
log - ```reactive<{line:string, dev?: boolean}[]>;```  
* The array that is used to show event outcomes to Player, as well as dev logs while running in a dev environment.  

readFromLine - ```Ref(Number)```  
* Number to indicate what line to start showing the log from.
* This is used in ```clear()``` to empty out what is shown within the ```<EventLog>``` but does not delete the contents of ```log```  
## Methods:  
Add Log Line - ```addLogLine(line: string, dev: boolean = false)=>void```
* Handler that can be access throughout game to add a singular line to ```<EventLog>```.
* line is required as a string, and will be rendered as is within a ```<p>``` tag within EventLog.
* dev is not required, and it is suggested to omit it for any lines meant for the player to see. It is only used within a dev environment to help debugging, and verifying game is functioning as expected.
Add Log Lines = ```addLogLines(lines: {line:string, dev?: boolean}[])```
* Similar to ```addLogLine```, but takes an array of lines.
* If only one line is required to be displayed it is suggested to use ```addLogLine``` for a more performant operation.
* ```dev``` argument is optional, and can be set independently for each line. It will be converted to ```false``` when not provided.
* Lines will be inserted in the order they are provided. the first element of the array will be the first added to ```<EventLog>```, which scrolls down when adding log lines.
Example:
```
const logLines = [{line: 'string #1'}, {line: 'string #2'}, {line: 'string #3'}]'
addLogLines(logLines);
```  
Will display in ```<EventLog>``` in the order:  
```
> string #1
> string #2
> string #3
```  
This may seem obvious, but is provided for clarity on what order the lines will be added.  
## Testing:  
* Unit Tests for this composable are provided in: ```src/__tests__/EventLog.spec.ts```  