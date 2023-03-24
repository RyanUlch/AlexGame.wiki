# Event Log - ```src/components/EventLog.vue```
## Description:  
* The event log is an on-screen window showing log updates while playing the game. These could include things like "Player used X Ability", or "Player received # damage"  
* Event log is changed using the Log Composable to add lines to the log.
* When running in a development build, all log lines will be shown, when in production, and lines marked ```dev: true``` will be excluded. (See Log Composable for details).  
## Properties: None  
* Use ```logComposable.ts``` to interact with ```<EventLog>```