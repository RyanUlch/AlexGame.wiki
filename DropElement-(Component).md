# Drop Element - ```src/components/DragAndDrop/DropElement.vue```  
## Properties:  
```
dropElementIndex: number;
dragElementType: string;
```  
## Property Breakdown:  
### Drop Element Index: ```dropElementIndex: number```  
* Index used to allow user to know what Drop Element a Drag Element is being dropped from and into.  
### Drag Element Type: ```dragElementType: string```  
* Type used to tell what Drag Elements are allowed into this element.  
## Example Implementation:  
```
<DropElement
    class="container cardContainer"
    v-for="(container, containerIndex) in cardContainers"
    :key="containerIndex"
    :dropElementIndex="containerIndex"
    dragElementType="card"
>
    ...
</DropElement>
```  