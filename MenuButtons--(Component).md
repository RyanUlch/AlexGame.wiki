# Menu Buttons - ```src/components/MenuButtons/MenuButtons.vue```
## Properties:
```
btnInfoArray: {
    imgFileName: string,
    tooltip: string,
    modalHandler: ()=>void,
}[];
```
## Property Breakdown:  
### Button Array: ``` btnInfoArray: {...}[] ```  
* An array of objects used to display as many buttons as provided within one component call.  
* The array of objects is required even when rendering a singular button. However this component was designed specifically to render multiple buttons within a tight grouping.  
### File Name: ```imgFileName: string```  
* Icon image within the path: ```'src/assets/UI/menuBtnIcons/{imgFileName}.png'```  
* File path is locked into project directory, and only need to provide the file name (without '.png') to use as the background image on the button.  
### Tooltip: ```tooltip: string```  
* Provided tooltip will be displayed when user hovers over specific button.
* You are allowed to provide an empty string. However this goes against A11y; it is recommended to always provide a descriptive tooltip.
### Modal Handler: ```modalHandler: ()=>void```  
* Button being clicked automatically prevents default reloading of page.
* When the button is clicked, it will run the handler provided with no event arguments.
* Suggested to have a simple handler that changes a state/stores boolean value to true.
#### Example:
```
const openInventoryModal = () => {
    invModal.value = true;
}
```  
***  
## Example Implementation:
```  
// In Store, or within <Script>:
const invModal = ref(false);
const plaModal = ref(false);
const openInventoryModal = () => { invModal.value = true };
const openPlayerModal = () => { plaModal.value = true };

const menuButtons = [
    {
        imgFileName: 'inventory',
        tooltip: 'Opens Player's inventory',
        modalHandler: openInventoryModal,
    },
    {
        imgFileName: 'player',
        tooltip: 'Opens Player's stats and skills',
        modalHandler: openPlayerModal,
    },
];

// In Template of component calling <MenuButtons>
<MenuButtons :btnInfoArray="menuButtons" />

```