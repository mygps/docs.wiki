# User Manual
* [CARS](#CARS)
* * [Groups](#groups-of-units)
* * [Units](#units)
* [Geo Items](#geo-items)
* * [Geozones](#Geozones)
* * [Geopoints](#Geopoints)
* [Notifications](#Notifications)
* * [Creating a Notification](#creating-a-notification)
* [Maintenance](#maintenance)
* * [Plans](#1-plan)
* * * [List of Plans](#list-of-plans)
* * * [Dashboard](#dashboard)
* * * *  [Maintenance Statistics](#maintenance-statistics)
* * * *  [Nearest Maintenance](#nearest-maintenance)
* * * *  [Budget](#budget)
* * * *  [Completed Maintenance](#completed-maintenance)
* * [Create Plan](#create-plan)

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



3. Linear. Geozones with a linear-type shape is designed to create a control zone in the form of a line to cover streets, lanes, etc.


To create a geozone, set the first point on the map. Then, clicking on the geozone virtual boundary, form a line of the required length. As is the case of the geozone arbitrary for, each straight line includes three points: the beginning, the end and the middle. You can move and delete these points in the same way.


In order to increase the geozone width, set the desired value in the additional field Geozone width. This will make the geozone more visible for a small scale map.


In order to complete the geozone construction, double-click the button on the location of the last point.

![image](https://user-images.githubusercontent.com/8437694/52265552-ca9cb900-294d-11e9-902a-ab8386ef6f7e.png)

In order to change the location of the boundaries of the geozone with a linear shape, click on any point of the border and, without releasing the mouse button, drag it to a new location.

When the mouse is moved over the geozone, the tooltip displays the geozone name. Click on it to get additional information on the geozone.

To edit the geozone parameters, you should unfold the group that includes this geozone, and click on the icon  ![image](https://user-images.githubusercontent.com/8437694/52261982-878a1800-2944-11e9-9a95-841aa47af768.png) opposite its name.


[UP to User Manual](#user-manual)
***

### Geopoints


he geopoint is specified coordinates of a city or tags.

To create a geopoint, click on the icon +  opposite to the Geopoints switch. As a result, the form for creating a geopoint will be displayed on the screen.

![image](https://user-images.githubusercontent.com/8437694/52265983-b73e1d80-294e-11e9-8989-13a53db3c164.png)


Each geopoint should belong to a group of geopoints. You can select an existing group or create a new one. To create a new group, click the icon  and enter the name of the new group.


Next, fill in the form fields:
* Geopoint Group;
* Geopoint name;
* Description;

After filling the fields, select the required map scale and set the geotag with a mouse click.

![image](https://user-images.githubusercontent.com/8437694/52267295-1fdac980-2952-11e9-9106-41fe774a4314.png)


In order to change the geopoint position, click on the point and, without releasing the mouse button, “drag” it to a new location. You can move the point only when the point parameters are open during its creation or editing.

When the mouse is moved over the geopoint, the tooltip displays the name of the geopoint. Click on it to get additional information on the geopoint.

To edit geopoint parameters, maximize the group that includes this geopoint, and click on the icon  ![image](https://user-images.githubusercontent.com/8437694/52261982-878a1800-2944-11e9-9a95-841aa47af768.png) opposite its name.


[UP to User Manual](#user-manual)
***
# Notifications

MyGps monitoring system allows you to constantly monitor units even in cases where you do not have a computer nearby or Internet access. You can send notifications via both e-mail and SMS messages. Unauthorized movement of the unit, when it is supposed to be in the parking lot, exceeding the speed limit in a certain geozone, etc. – notifications of these actions will allow controlling the activity of the unit without constant analysis and data monitoring.

The received notifications are saved as a list. The list of notifications depends on the selected notification in the workspace of ​​the window. To enable display of all notifications, click on the All notifications line.

By clicking on a line, the position of the unit at a given time is displayed on the map.

![image](https://user-images.githubusercontent.com/8437694/52268661-86adb200-2955-11e9-8d43-103b4c16ff13.png)


[UP to User Manual](#user-manual)
***
###  Creating a Notification

To create a new notification, click on the icon  ![image](https://user-images.githubusercontent.com/8437694/52268993-629ea080-2956-11e9-8800-93e4707ecc7f.png) . As a result, the form for creating a notification will be displayed.

The creation of the notification is divided into four steps.

Name
Enter the notification name. The name is displayed in the workspace.

![image](https://user-images.githubusercontent.com/8437694/52269248-fc664d80-2956-11e9-8d83-df6f204ad2e3.png)


To proceed to the next step, click Next.

Unit


Make a list of monitored units by selecting checkboxes with the desired name. To search for units quickly, the Search field is provided. When you enter the name of the unit, auto-selection is activated.

To select all units at once, select the Select All checkbox.


![image](https://user-images.githubusercontent.com/8437694/52269444-86aeb180-2957-11e9-8a0b-13d7c445402f.png)

To proceed to the next step, click Next.

Condition
Specify the condition for sending a notification.


![image](https://user-images.githubusercontent.com/8437694/52269499-ae9e1500-2957-11e9-9a99-f0ef012ec8a7.png)


You may create up to three notifications at once. A notification will be sent when all the conditions apply. To create a new condition, click ![image](https://user-images.githubusercontent.com/8437694/52269166-cb861880-2956-11e9-9883-057e746e7c30.png)
. To delete a condition, click  in the tab with the corresponding name.
In the Type field, select the type of monitoring that will be used to monitor the unit. The type list is not editable.

The set of form fields depends on the selected type. The following types are available:

1. Parameter control – the notification is sent when the value of the specified parameter:

* is within the range bounded by the lower and upper limits, or
* is outside the range, or
* has an equal value.



The triggering condition is selected from the drop-down list in the Triggering field.

When you enter a parameter name, auto-selection is activated.

![image](https://user-images.githubusercontent.com/8437694/52269549-d4c3b500-2957-11e9-8f99-7c05bed45318.png)



**Geozone entry control** – notification is sent when the unit enters the specified geozone(s).
To select all **geozones**, select the Select All checkbox.

![image](https://user-images.githubusercontent.com/8437694/52269595-f2911a00-2957-11e9-9ca8-e1e0774cfada.png)


Geozone exit control – the notification is sent when the unit leaves the specified geozone.

To select all geozones, select the **Select All** checkbox.

**Geopoint approach** – the notification is sent when the unit approaches the specified geopoint at a certain distance.

The boundary distance is the radius of the circle with its center in the form of the indicated point, the distance is indicated in kilometers.

![image](https://user-images.githubusercontent.com/8437694/52269636-0f2d5200-2958-11e9-9cb7-d1d9efa2025c.png)

**Distancing from the geopoint** – the notification is sent when the unit moves away from the specified geopoint at a certain distance.

The boundary distance is the radius of the circle with its center in the form of the indicated point; the distance is indicated in kilometers.

**Loss of communication** – the notification is sent when the time between messages from the unit exceeds the specified limit value.



![image](https://user-images.githubusercontent.com/8437694/52269248-fc664d80-2956-11e9-8d83-df6f204ad2e3.png)


**Sensor monitoring **– the notification is sent when the value of the specified parameter:

is within the range bounded by the lower and upper limits, or
is outside the range, or
has an equal value.
The triggering condition is selected from the drop-down list in the **Triggering **field.

![image](https://user-images.githubusercontent.com/8437694/52269859-a692a500-2958-11e9-8642-885b3166e3b2.png)

**Unit Approaching** – the notification is sent when the unit approaches a different unit at a certain distance. Select units by marking the checkbox opposite the name of the corresponding unit. The notification will be sent when any two selected units approach the specified distance.

The boundary distance is the radius of the circle with its center in the form of the indicated unit, the distance is indicated in kilometers.

![image](https://user-images.githubusercontent.com/8437694/52269879-bad6a200-2958-11e9-9d8e-f9ba9918be90.png)

Minimum overspeeding – the notification is sent when the specified minimum speed limit is exceeded.

To proceed to the next step, click Next.

Notifications
At this step, you need to specify the type of notification, i. e. the way notifications are delivered to the user.

![image](https://user-images.githubusercontent.com/8437694/52269909-d0e46280-2958-11e9-8fda-b27e69e02559.png)


The following notification types are available:

* E-mail – sending notifications to the specified email address. The address is indicated in the additional field, which is displayed after selecting this type of notification;
* SMS – sending notifications to the specified phone number. The number is indicated in the additional field which is displayed after selecting this type of notification;
* Online – displaying notifications on the screen in real time. In this case, the following notification will be displayed:

* HTTP – sending notifications to the specified server address. The address is indicated in the additional field, which is displayed after selecting this type of notification;
* Command – sending a command to the unit. The command is specified in the additional field which is displayed after selecting this type of alert.


A text message that the user will see upon receiving a notification should be entered in the Text message field.

You can specify up to two types of notifications. To select an additional type, click ![image](https://user-images.githubusercontent.com/8437694/52269166-cb861880-2956-11e9-9883-057e746e7c30.png). To delete the delivery type, click  in the tab with the corresponding type.

After filling in all the fields, click the Save button to save the changes and create a new notification.

[UP to User Manual](#user-manual)
***

# Maintenance

The “Maintenance” module is intended to plan and monitor vehicle maintenance, as well as to predict the onset of a maintenance date based on engine hours and vehicle mileage. The module is divided into 2 main tabs:

### 1. Plan

The tab is intended to plan works and costs on vehicle maintenance, as well as for monitoring data on completed, planned and overdue works, presented in graphical form.

The tab is divided into a [List of Plans](#list-of-plans) in the workspace and a [dashboard](#dashboard) . 

![image](https://user-images.githubusercontent.com/8437694/52326900-8d92fe00-2a03-11e9-8d9d-d38ac79babce.png)

### List of Plans


![image](https://user-images.githubusercontent.com/8437694/52326942-b74c2500-2a03-11e9-8a22-c988a57415f1.png)

The workspace is a list of all the plans of an account. The number of works in the plan is displayed opposite each plan. When you click on the plan, the list of the plan works is displayed, and the information panel displays data on the plan for the period +/- 30 days from the current date by default. If necessary, the user can change the period in the corresponding period change field.

 ![image](https://user-images.githubusercontent.com/8437694/52326988-e82c5a00-2a03-11e9-950f-a112015f35a8.png) **Note:**

_The maximum possible period: +/- 30 days from the current date._


When you click on the ![image](https://user-images.githubusercontent.com/8437694/52327115-5c66fd80-2a04-11e9-935f-7f293cb9eb30.png)
  icon the maintenance schedule on the plan will be opened in the dashboard place. Read more about the schedule on the Schedule page. .

[UP to User Manual](#user-manual)
***
### Dashboard


![image](https://user-images.githubusercontent.com/8437694/52327242-dd25f980-2a04-11e9-8744-600e70d74054.png)

The dashboard is divided into 4 screens:


* [Maintenance Statistics](#maintenance-statistics)
* [Nearest Maintenance](#nearest-maintenance)
* [Budget](#budget)
* [Completed Maintenance](#completed-maintenance)

###  Maintenance Statistics
![image](https://user-images.githubusercontent.com/8437694/52327331-342bce80-2a05-11e9-9891-8af828e626de.png)


The **Maintenance Statistics** screen is presented in the form of 2 charts and general information on the works:

The work status chart displays the percentage of completed, planned, and overdue maintenance works for a specified period of time.
The work types chart shows the percentage of all work of the plan (s) by type for a specified period of time.
Information on the completed works includes: Budget for works, Actual expenses, Excess of budget, Number of completed works, Number of units.
Information on planned works includes: Budget for works, Number of works, Number of units
Information on overdue works: Budget for work, Number of works, Number of units

### Nearest Maintenance

![image](https://user-images.githubusercontent.com/8437694/52327607-2460ba00-2a06-11e9-9e24-71d6c58ccfad.png)


The Nearest Maintenance screen is a table displaying information about the nearest maintenance or overdue maintenance works.

The table presents the following data:

* Unit name
* Date of planned maintenance work
* Maintenance Status
* Type of work


**Maintenance Status:**

![image](https://user-images.githubusercontent.com/8437694/52327720-83263380-2a06-11e9-8d8d-5303ebd32f77.png)


### Budget


![image](https://user-images.githubusercontent.com/8437694/52327790-bd8fd080-2a06-11e9-8cb8-c98afabb71e0.png)


### Completed Maintenance

![image](https://user-images.githubusercontent.com/8437694/52327852-f62faa00-2a06-11e9-894d-978384fea4e8.png)

The screen consists of 3 graphs showing the difference between the planned and actual costs of the maintenance work performed:

* **Works**. Displays the difference between the planned and actual costs of providing maintenance services.
* **Materials**. Displays the difference between the planned and actual costs of materials required for maintenance work.
* **Total**. Displays the difference between the planned and actual costs of work performed, taking into account the cost of services and materials.



[UP to User Manual](#user-manual)
***

# Create Plan

To create a plan, click on the icon ![image](https://user-images.githubusercontent.com/8437694/52268993-629ea080-2956-11e9-8800-93e4707ecc7f.png) next to the name of the “PLAN” tab in the workspace.

The screen will display the form of creating a plan, divided into tabs:

* Name
* Units
* Works
* Cost
* Last Maintenance

### Name
![image](https://user-images.githubusercontent.com/8437694/52328842-71468f80-2a0a-11e9-88e5-dad31eb19f0e.png)

The name of the plan is filled in any form. After specifying the name, press the «Next» button.


### Units
![image](https://user-images.githubusercontent.com/8437694/52328869-8b806d80-2a0a-11e9-8565-64226eea138a.png)

The unit selection tab is a list of available units with current mileage and engine hours. For the convenience of selecting the necessary units, a search by the name of the unit, as well as filters by the presence of mileage and engine hours counters, are implemented.


 ![image](https://user-images.githubusercontent.com/8437694/52326988-e82c5a00-2a03-11e9-950f-a112015f35a8.png) **Note:**  
Depending on the availability of mileage and engine hours counters, various calculation algorithms are available for prediction of the date of the onset of maintenance.

_After selecting the necessary units for the plan, press the «Next» button._

### Works

It's necessary to specify the type of work and calculation algorithm to add work.

![image](https://user-images.githubusercontent.com/8437694/52328948-cd111880-2a0a-11e9-8d6b-3061e69418e8.png)


Types of Works:

* Lubricants
* Planned maintenance
* Repair
* Tire replacement


If you need to specify your own type of work, please, enter it in any form.

![image](https://user-images.githubusercontent.com/8437694/52326988-e82c5a00-2a03-11e9-950f-a112015f35a8.png) **Note:**  

Your own type of work will be calculated as Other type of work of the [Maintenance Statistics](#maintenance-statistics) chart of the Dashboard.



* **Calculation Algorithm:**

**Date**. When this calculation algorithm is selected, an additional field for entering the date of the planned maintenance appears. The calculation algorithm is available for all units.

![image](https://user-images.githubusercontent.com/8437694/52329094-31cc7300-2a0b-11e9-8dab-44de714ed806.png)

* **Period of Time. **When this calculation algorithm is selected, an additional field for entering the maintenance period in days appears. The calculation algorithm is available for all units.


![image](https://user-images.githubusercontent.com/8437694/52329140-588aa980-2a0b-11e9-8f75-467816d07928.png)

* **Engine Hours.** When this calculation algorithm is selected, an additional field for entering the value of the engine hours, at which maintenance is planned, appears. The calculation algorithm is available for units with counter of engine hours.

![image](https://user-images.githubusercontent.com/8437694/52329172-748e4b00-2a0b-11e9-8384-f50177d00508.png)

* **Engine Hours Period.** When this calculation algorithm is selected, an additional field for entering the maintenance period in engine hours appears. The calculation algorithm is available for units with counter of engine hours.

![image](https://user-images.githubusercontent.com/8437694/52329228-8e2f9280-2a0b-11e9-87bd-1573d1e5b67f.png)


* **Mileage.** When this calculation algorithm is selected, an additional field for entering the mileage value, at which the maintenance is planned, appears. The calculation algorithm is available for units with counter of mileage.

![image](https://user-images.githubusercontent.com/8437694/52329250-a69fad00-2a0b-11e9-807b-121208d9b361.png)

* **Mileage Period**. When this calculation algorithm is selected, an additional field for entering the mainatenance period in distance measuring units appears. The calculation algorithm is available for units with counter of mileage.

![image](https://user-images.githubusercontent.com/8437694/52329291-ca62f300-2a0b-11e9-9aa9-7221953d46e2.png)

To add another work to the plan, click on the icon ![image](https://user-images.githubusercontent.com/8437694/52268993-629ea080-2956-11e9-8800-93e4707ecc7f.png) . Up to 5 works can be added to the plan..

After specifying all the necessary types of work, click «Next» button..

### Cost


![image](https://user-images.githubusercontent.com/8437694/52329411-23328b80-2a0c-11e9-8889-0238e1a4511a.png)


This tab is a list of previously mentioned works, for each of which you must specify::

*** Duration of work. **Specified in the format hh:mm.
*** Cost of work. **It is specified in the currency of the user account. The currency is not selected by default. To specify the currency please go to the user interface settings.
* **Materials.** The materials used for performance of work are specified in any format.
* **Cost of materials.** It is specified in the currency of the user account. The currency is not selected by default. To specify the currency please go to the user interface settings.

After specifying all the costs on each job, press “Next” button.


### Last Maintenance


This tab is a list of the works, containing a list of units. Depending on the calculation algorithm it's necessary to specify data on the last maintenance work for each unit.

It's necessary to specify last maintenance date or purchase date if the calculation algorithm is **“Period of time”**.

![image](https://user-images.githubusercontent.com/8437694/52329483-54ab5700-2a0c-11e9-904e-a610ec2d139e.png)

It's necessary to specify the number of engine hours at the time of last maintenance if the calculation algorithm is **“ Engine Hours Period ”**

![image](https://user-images.githubusercontent.com/8437694/52329554-87ede600-2a0c-11e9-9a40-81b136fb497e.png)

It's necessary to specify the mileage at the time of the last maintenance if the calculation algorithm is **“Mileage Period”**

![image](https://user-images.githubusercontent.com/8437694/52329578-a2c05a80-2a0c-11e9-8902-482ce3287a71.png)


It's possible to specify data for the multiple units by checkboxes and entering data in the **“For all selected units”** field.

After specifying all the data on the last maintenance, press the “ Save ” button to complete the creation of the plan.

[UP to User Manual](#user-manual)
***















