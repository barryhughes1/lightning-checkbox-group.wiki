Welcome to the hands-on tutorial to create reusable lightning components.

The final solution is to create 2 components, one allowing for the selection of one or more checkboxes and the other to display a list of records that can be filtered based on values passed in to it.

A screenshot of the final solution:

![screengrab of final solution with 2 components side-by-side](https://devinthecloud.files.wordpress.com/2017/09/surfforce_final.png)

The checkbox component (on the left hand side) will consist of 3 nested components. The administrator will be allowed to configure the list of options by selecting a picklist field in an Salesforce Object OR adding their own values. The Checkbox component will also include an optional 'All' option that will disable all other checkbox options in the group.

The checkbox group is designed to be re-usable and configurable by administrators. It can also be re-used by developers in other situations - in forms for example.

The app builder will be used to create the final solution using the 2 components and setting parameters to determine final behaviour.

The tutorial is made up of 9 sections, each with a number of steps. The first module goes through the process of getting and setting up a new Salesforce Developer Edition org which will be used for the tutorial.