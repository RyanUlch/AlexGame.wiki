# Drag Element - ```src/components/DragAndDrop/DragElement.vue```  
## Properties:
```
dragInit?: {
    dragType: number | string;
    dragId: number;
    dropId: number;
    dropHandler: (
        dropType: number | string,
        dragID: number,
        droppedIntoId: number | string,
        droppedFromId: number | string,
    ) => void;
};
startingOffset?: [string, string];
bounds?: {
    top?: number;
    right?: number;
    bottom?: number;
    left?: number;
};
preventX?: boolean;
preventY?: boolean;
hoverClass?: string;
canBeDropped?: (dragType: number | string, dragId: number | string) => boolean;
disabled?: boolean;
```  
## Property Breakdown:  
### Drag Initializer: ```dragInit?: {...}```  
* Optional - Used when drag element needs to be assigned to specific Drop Elements.  
### Drag Type: ```dragType: number | string```  
* Supplied to restrict Drag Elements being dropped into elements with the same Drag Type.  
### Drag ID: ```dragId: number```  
* The ID given to track which Drag elements are being moved where.
### Drop ID: ```dropId: number```  
* The ID of the Drop Element the card starts in (if any).
### Drop Handler:  
```
dropHandler: (  
    dropType: number | string,  
    dragID: number,  
    droppedIntoId: number | string,  
    droppedFromId: number | string,  
) => void;  
```  
* Callback called when element is dropped over a valid Drop Element.
* Should allow user to move element properly within own state/store.
### Starting Offset: ```startingOffset?: [string, string]```  
* Optional - Used when you want to move the element relative to it's starting location.
* Strings can be any valid CSS size units.
### Bounds:  
```
bounds?: {
    top?: number;
    right?: number;
    bottom?: number;
    left?: number;
};
```  
* Optional - Used when you want to constrict the movement to a certain area.  
* All directions are optional to allow blocking the element in only one (or more) direction(s).  
* Bounds are based in pixels, and relative to the window.  
### Prevent Movement: ```preventX?: boolean```, ```preventY?: boolean```  
* Optional - Used to prevent movement in a single axis.  
* Although you can set both "X" and "Y" to true, it is recommended to use ```disabled: boolean``` instead as that also allows setting styles to indicate the disabled status.  
### Hover Styles: ```hoverClass?: string```  
* Optional - Used to give Drag Element special styles from the parent element while the element is being dragged over a valid Drop Element.  
* Will only trigger when the Drag Element is over a Drop Element that has the same Drag Type. This will include when over the original Drop Element.  
### Drop Check Callback: ```canBeDropped?: (dragType: number | string, dragId: number | string) => boolean```  
* Optional - Used when you want to prevent certain Drag Elements from being dropped (or extra checks to confirm it can be dropped).  
* It will supply the type of drag element, and the ID of the dragged element.  
### Disabled: ```disabled?: boolean```  
* Optional - Used to disable the movement of the specific Drag Element.  
***  
## Example Implementation:  
```
<DragElement
    v-for="card in cardContainers[containerIndex].entries"
    :key="card.id"
    hover-class="valid"
    class="card"
    :drag-init="{
        dragType: 'card',
        dragId: card.id,
        dropId: containerIndex,
        dropHandler: onValidDrop,
    }"
    :canBeDropped="preventSecondElement"
>
    {{ "I'm a card" }}
</DragElement>
```  