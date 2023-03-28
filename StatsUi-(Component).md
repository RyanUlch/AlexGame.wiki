# Stats UI - ```src/components/StatsUi/StatsUi.vue```  
## Properties:
```
tooltip: string;
iconFileBase: string;
isIconBased: boolean;
value: number;
maxValue: number;
hasPartialIcons?: boolean;
```

## Property Breakdown:  
### Tooltip: ```tooltip: string```  
* The tooltip to display to the user. Can be used to supply the real-time values of the stat.  
### Icon Filename Base: ```iconFileBase: string;```  
* The base name of the file within: ```'src/assets/UI/StatsIcons/{iconFileBase}.png'```  
* If using icons to display the stat, '-0' and '-1' will be appended to the filename to indicate empty and full icons.
* If using icons and you have partial icons available, the appended values will be '-0', '-1', and '-2'. '-2' becoming the "full" amount, and '-1' being the partial icon.
* Files need to be placed in the correct folder, string only takes the filename and not the filepath, nor the specific icon value.  
* * ✔️ iconFileBase: 'health';  
* * ❌ iconFileBase: '../icons/health';  
* * ❌ iconFileBase: 'health.png';  
### Stat is Icon Based: ```isIconBased: boolean```  
* set to true when using icons to represent the stat rather than numbers.
* * :heart: :heart: :heart: vs. :heart: Health: 3/3  
### Stat Value: ```value: number```  
* The reactive value from a game store to indicate the stats current value. 
* Can only be integers to work with icon based statistics.
### Maximum Stat Value: ```maxValue: number```  
* The highest value that can be reached currently.
* If using Icons, the max value will be shown as icons (hasPartialIcons varies), using ```value``` shows how many points are available over the amount spent.
* If not using Icons, the values will be shown in a ```value/maxValue``` format.
### ```hasPartialIcons: boolean