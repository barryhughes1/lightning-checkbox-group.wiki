Checkbox group, with 'All' option, available as a Lightning Component

The 'CheckboxDemoApp.app' will launch a demo of the checkbox group.

The 'Filter_CheckboxGroup' contains the checkbox group and has the attributes:

label - field label fieldParentFieldSet - name of the attribute to hold the values selected values - a list of the options to be available EnableDisableAll - if set to "yes", choosing the 'All' option will disable al other options.

TUTORIAL TO MAKE THIS FUNCTIONALITY WITHOUT CLONING

Create a new Lightning Component called 'Checkbox_Element'

    <aura:component access="global">
      <aura:attribute name="fieldName" type="String" default="" />
      <aura:attribute name="fieldLabel" type="String" default="" />
      <aura:attribute name="fieldParentFieldSet" type="String" default="" />
      <aura:attribute name="fieldValue" type="Boolean" default="false" />
      <aura:attribute name="fieldDisabled" type="Boolean" default="false" />
    
      <!-- Step 9: Register the change event ... to be added in Step 9 -->
   
      <label class="slds-checkbox">
        <ui:inputCheckbox aura:Id="chkbox" 
                          value="{!v.fieldValue}" 
                          change="{!c.onCheck}" 
                          disabled="{!v.fieldDisabled}" />
        <span class="slds-checkbox--faux" />
        <span class="slds-form-element__label">{!v.fieldLabel}</span>
      </label>
    </aura:component>

Save the component.

Click 'Create' in the Controller option on the Left Hand Side. Replace contents of the Controller with the following:

    ({
      onCheck: function(component) {
    	// TO be completed in Step 8
      }
    })

AND SAVE!