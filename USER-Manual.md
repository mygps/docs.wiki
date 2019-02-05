# User Manual
* [CARS](#CARS)
* * [Groups](#groups-of-units)
* * [Units](#units)
* [Geo Items](#geo-items)
* * [Geozones](#Geozones)
* * [Geopoints](#Geopoints)

# CARS
***

On the Vehicles tab, the current position and state of the units are monitored. This is the main tab of the program.
![capture](https://user-images.githubusercontent.com/8437694/52261006-565c1880-2941-11e9-8829-9331d8f284b2.PNG)

the following functions are available on the Vehicles tab:

* Creating a group of units;
* Tracking the position of an unit and a group of units;
* Obtaining information on the unit;
* Displaying units on the map according to filter conditions;
* Getting quick access to the main functions of other workspaces.

The Vehicles workspace contains two tabs:

* **[Groups](#groups-of-units)* - a list of groups of units;*
* **[Units](#units)* - a list of units.*

The functional description is given below in the relevant subsections. The bottom of the workspace provides a panel for filtering and searching for units. The panel contains the following elements:

![capture](https://user-images.githubusercontent.com/8437694/52260849-ccac4b00-2940-11e9-9621-d1860841918e.PNG)

When the status is selected, the Groups and units tabs display units only with the selected status. 

*  available after activation in settings menu.

***
# Units

***
When the Units switch is clicked, a list of units is displayed. The list contains units that are independently added by the user from the general list of units. The map will display all units of the generated list. The information on the units is updated automatically every 20 seconds.

*** _Attention! Units are created and edited in the Admin panel._**

To add units, a drop-down list is provided. Add an unit by clicking on its name. To add or remove all units, select Select All or Delete All, respectively.



![image](https://user-images.githubusercontent.com/8437694/52261267-4b55b800-2942-11e9-8293-7abe40c448be.png)

To search for units quickly, a text field is provided. Search is performed as new characters are entered.

The following elements are located in the line with the name of the unit:

![image](https://user-images.githubusercontent.com/8437694/52261378-a7204100-2942-11e9-9764-e5633f6d6d42.png)


### Editing

This form is intended for editing information on the unit.


![image](https://user-images.githubusercontent.com/8437694/52261696-98865980-2943-11e9-8925-c711ca0c6b6f.png)




![image](https://user-images.githubusercontent.com/8437694/52261603-5826db80-2943-11e9-8398-ee79746e6f17.png)

Click the Save button to save the changes made.


[UP to User Manual](#user-manual)
***

# Groups of Units

The Groups tab contains a list of independently created groups and serves to combine objects.

![image](https://user-images.githubusercontent.com/8437694/52261829-fdda4a80-2943-11e9-88b1-99c804e457c4.png)

The following elements are located in the group header line:
![image](https://user-images.githubusercontent.com/8437694/52261871-25c9ae00-2944-11e9-9426-a53180e65a03.png)


When you click on the group name, the list of objects included in the group maximizes. All group objects are displayed on the map. The map is scaled so that all objects are displayed simultaneously.

If several groups are maximized, all objects included in the maximized groups will be displayed on the map.

A set of object controls repeats a set of controls available on the [Units](#units) tab.

### Edit the group

To edit the group, click the icon ![image](https://user-images.githubusercontent.com/8437694/52261982-878a1800-2944-11e9-9a95-841aa47af768.png) opposite the name of the corresponding group, which opens the form Edit the group.

The group edit form allows performing the following actions:
* Change the group name;
* Change the group icon;
* Change the list of objects in the group.

Click the icon Save to save the changes.

To delete the group, click the icon ![image](https://user-images.githubusercontent.com/8437694/52262477-003da400-2946-11e9-8c9c-1c31e5f79d4d.png)  opposite the name of the corresponding group.

[UP to User Manual](#user-manual)
***

# Geo Items

With the help of Geo-objects, MyGps monitoring system allows you to monitor when the unit visits pre-set locations.

![image](https://user-images.githubusercontent.com/8437694/52263207-f9179580-2947-11e9-973a-dedd985d8672.png)

The following functions are available on the GEOITEMS tab:


* Creation and editing of geozones;
* Creation and editing of geopoints.

At the top of the workspace are the switches Geozone and Geopoint. When you click on a specific switch button, a list of groups is displayed, including the set of geozones or geopoints added, respectively. When you click on the group name, the list of Geo-objects that make up the group unfolds. All geo-objects of the group are displayed on the map. The map is scaled so that all Geo-objects are displayed simultaneously.

The following elements are located in the group header row:

![image](https://user-images.githubusercontent.com/8437694/52264847-09317400-294c-11e9-85bf-ae94f3cf88a2.png)


When the group is deleted, all Geo-objects in it are deleted as well.

[UP to User Manual](#user-manual)
***


### Geozones

The geozone is a virtually specified area on the electronic map of the system.

To create a geozone, click  + opposite the Geozones switch. As a result, the form for creating a geozone will be displayed on the screen.

![image](https://user-images.githubusercontent.com/8437694/52265112-c4f2a380-294c-11e9-920f-eb64bf824a8b.png)

Each geozone must belong to a group of geozones. You can select an existing group or create a new one. To create a new group, click on the icon +   and enter the name of the new group.

Then fill in the form fields:

Color – Geozone color selected from the palette;
* Geozone name;
* Maximum speed – Maximum speed within the geozone. Later, this value can be used to configure notifications when the unit exceeds the maximum speed within the current geozone;
* Description;
* Time Window. 

There are three types of geozones:

1. Round. If you select the round shape, you should set the geozone center on the map and, without releasing the mouse button, select the desired radius, and then release the mouse button.

In order to move the geozone, you should click on its center and, without releasing the mouse button, change its location. Using the point on the circle boundary of the, you can change the radius of the geozone in the same way.

![image](https://user-images.githubusercontent.com/8437694/52265378-5c57f680-294d-11e9-95d4-4db1f41ab919.png)




2. Arbitrary. This form is designed to create a geozone of any shape with any number of points, which allows achieving high accuracy in the formation of the geozone boundary. To create a geozone, set the first point on the map. Then, clicking on the virtual geozone boundary, form the control area of ​​the required shape. To complete the form construction, click on the first point.

![image](https://user-images.githubusercontent.com/8437694/52265442-8b6e6800-294d-11e9-861c-b6031b0d1b63.png)

Each straight line consists of three points: the beginning, the end and the middle, which is designated by a point of a different color. The points are movable: you need to click on any point of the border and, without releasing the mouse button, drag it to a new location. When you move the middle point, two new straight lines are created, on which the points denoting their middle are displayed.


To delete a point, click on the unnecessary point, which is the beginning or end of the line, with the left mouse button. The boundary is formed between the two extreme points.





