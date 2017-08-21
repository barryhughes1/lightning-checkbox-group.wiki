Image and blurb on the skeleton of the components and app.

Doing this for testing during the development.

Checkbox_Element

    <aura:component implements="force:appHostable,flexipage:availableForAllPageTypes" 
                access="global">
    
      EMPTY
    
    </aura:component>



Checkbox Group (re-usable parent for a number of related checkboxes). 

    <aura:component implements="force:appHostable,flexipage:availableForAllPageTypes" 
                access="global">
    
      <c:Checkbox_Element />
    
    </aura:component>

Design and documentation must be completed.


Checkbox Demo Component

    <aura:component implements="force:appHostable,flexipage:availableForAllPageTypes" 
                access="global">
      <c:CheckboxGroup />
    </aura:component>


Our demo application

    <aura:application extends="force:slds">
      <c:CheckboxDemo />
    </aura:application>


