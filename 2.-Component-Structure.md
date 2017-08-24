Image and blurb on the skeleton of the components and app.

Doing this for testing during the development.

Checkbox_Element (an individual checkbox)

    <aura:component access="global">
    
      EMPTY
    
    </aura:component>



Checkbox Group (re-usable parent for a number of related checkboxes)

    <aura:component implements="force:appHostable,flexipage:availableForAllPageTypes" 
                access="global">
    
      <c:Checkbox_Element />
    
    </aura:component>

Design and documentation must be completed.


Checkbox Demo Component. (a component that contains a Checkbox Group). THIS IS MY RE-USABLE COMPONENT.

    <aura:component implements="force:appHostable,flexipage:availableForAllPageTypes" 
                access="global">
      <c:CheckboxGroup />
    </aura:component>


Our demo application

    <aura:application extends="force:slds">
      <c:CheckboxDemo />
    </aura:application>

So Preview (Screenshot) the application to see the message 'EMPTY'.


END GOAL
- add generic component for searching (eg) account by (eg) Industry and displaying results. And then (eg) Opportunity by (eg) Stage. This listens for the event fired by the Checkbox Demo and responds. Add this to an App Builder app with our checkbox.