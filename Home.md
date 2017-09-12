Welcome to the hands-on tutorial to create reusable lightning components.

The final solution is to create 2 components, one allowing for the selection of one or more checkboxes and the other to display a list of records that can be filtered based on values passed in to it.

The checkbox component will consist of 3 nested components. The administrator will be allowed to configure the list of options by selecting a picklist field in an object OR adding their own values. The Checkbox component will also include an optional 'All' option that will disable all other checkbox options in the group.

The app builder will be used to create the final solution using the 2 components and setting parameters to determine final behaviour.


![screengrab of final solution with 2 components side-by-side](https://devinthecloud.files.wordpress.com/2017/09/surfforce_final.png)



NOTE

The 'Filter_CheckboxGroup' contains the checkbox group and has the attributes:

label - field label fieldParentFieldSet - name of the attribute to hold the values selected values - a list of the options to be available EnableDisableAll - if set to "yes", choosing the 'All' option will disable al other options.

Checkbox group, with 'All' option, available as a Lightning Component

The 'CheckboxDemoApp.app' will launch a demo of the checkbox group.

The 'Filter_CheckboxGroup' contains the checkbox group and has the attributes:

label - field label fieldParentFieldSet - name of the attribute to hold the values selected values - a list of the options to be available EnableDisableAll - if set to "yes", choosing the 'All' option will disable al other options.


END GOAL

add generic component for searching (eg) account by (eg) Industry and displaying results. And then (eg) Opportunity by (eg) Stage. This listens for the event fired by the Checkbox Demo and responds. Add this to an App Builder app with our checkbox.