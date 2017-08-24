STEP 3. Create a new Lightning Component called 'CheckboxGroup'

    <aura:component implements="force:appHostable,flexipage:availableForAllPageTypes" 
                    access="global">
    
      <!-- 0. Includes & Dependencies -->
    
      <!-- 1. Attributes -->
      <aura:attribute name="fieldParentFieldSet" type="String" default=""
                      description="" />
      <aura:attribute name="label" type="String" default=""
                      description="" />
      <aura:attribute name="EnableDisableAll" type="String" default="no"
                      description="" />
      <aura:attribute name="values" type="String[]" default="[]"
                      description="" />
      <aura:attribute name="checkboxes" type="Object[]" default="[]"
                      description=""/>
    
      <!-- Handlers -->
      <aura:handler name="init" value="{!this}" action="{!c.doInit}"
                    description=""/>


      <!-- STEP 12. Checkbox_Element_Change Handler -->

      <!-- STEP 14. Detect a change in the checkboxes attribute -->
    
      <!-- STEP 16. Register an event to communicate results to the parent component -->
    
      <!-- 4. Methods -->
    
      <!-- 5. Layout -->
      <fieldset class="slds-form-element">
        <legend class="slds-form-element__legend slds-form-element__label">{!v.label}</legend>
        <div class="slds-form-element__control">
            <aura:iteration items="{!v.checkboxes}" var="item">
                  <c:Checkbox_Element fieldName="{!item.valueId}"
                                      fieldLabel="{!item.label}"
                                      fieldValue="{!item.value}"
                                      fieldParentFieldSet="checkboxes"
                                      fieldDisabled="{!item.disabled}" />
            </aura:iteration>
        </div>
      </fieldset> 
    
    </aura:component>

AND SAVE!

STEP 4. Add the following to the controller of the 'CheckboxGroup' component

    ({
      //Called from either another helper method or from the aura:initHandler call or an event, etc.
      doInit : function(component, event, helper) {
        // Populate Checkboxes
        var labelList = component.get("v.values");
        var optsList = [];
        for(var j=0; j<labelList.length; j=j+1) {
	optsList.push({       label:labelList[j],
                                                     valueId:'plans'+j,
                                                     value:false,
                                                    disabled:false     });
        }
        component.set("v.checkboxes", optsList);
      },
      updateCheckboxes : function(component, event, helper) {
    	// To be completed in Step 11
      },
      populateCheckboxes : function(component) {
    	// To be completed in Step 13
      }
    })

AND SAVE!