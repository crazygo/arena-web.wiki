Web Arena  - Balloon Guides
===========================

## 1. Balloon directive ##
```
<div class="ballonsWrap" data-ng-ballons data-key="dashboardBalloons"></div><!-- /.ballons -->
```
Here the **data-key** field value is used to define the JSON data node.  All the balloons added under this node will be displayed on adding this directive.

![](https://raw.githubusercontent.com/Sande3p/arena-web/ballon_guides/wiki/img/balloon1.png)

## 2. Adding balloon ##
1. Add balloon directive to the end of the page & also define the “data-key” value.
E.g.: <div class="ballonsWrap" data-ng-ballons data-key="dashboardBalloons"></div><!-- /.ballons -->

2. In JSON file (balloons.json) add balloons under dashboardBalloons.balloonsGuides or other similar node:
![](https://raw.githubusercontent.com/Sande3p/arena-web/ballon_guides/wiki/img/balloon2.png)

All the added balloons will be displayed for 1 time on the page where this directive is added.

Note: Add directive on a page (if not present) for the first time & from next time onwards simply update the JSON file to added update balloons, there is no need to update any html file. 

## Keywords
_id_ : Add a **unique id for each** release.  
_balloonGuides_ : All the balloons shall be listed under this node.  
_**attachTo**_ : jQeury path of the element/section to which the balloon is to  be attached.  
_width_ : Maximum witdh of the balloon.  
_content_ : Balloon Content.  
_height (optional)_ : Defines height of the balloon.  
_position (optional)_ : It can be  _leftAbove_, _rightAbove _& _rightBelow _. They define the position of the balloon. By default the position is _leftBelow_.  

***

## 3. Adding/removing/updating balloon guide to exiting directive ##
A. To add/remove/update balloon to existing directive simply add/remove/update new balloon under the “balloonGuide” node.  
B. id can also be update for each release to make the new balloons appears for 1 time.

## 4. Resetting balloons ##
To reset the balloons for a page update the **id** key field to a new value. 
After resetting, the balloons appear again on the page for 1 time.
![](https://raw.githubusercontent.com/Sande3p/arena-web/ballon_guides/wiki/img/balloon3.png)

***

**QAs**  

**Q.** We'd like to have a gerenal approach, like directives, so we can easily add ballon guides for different sections.   
**A.** Use the “attachTo” to define the jQuery path of the element/section to which balloon is to be added.  

**Q.** the Ballon Guide should be easily configured to show for different screen and different section.  
**A.** Fist time:  Add directive on different screens & then add data in JSON files.  
Next time onward: Only update the JSON file. Refer sections 2 & 3.  
 

**Q.** Since the Ballon Guide will be shown only once, for each release, there should be way to reset it, so we can show different content for different release.   
**A.** Update id. Refer 4. Resetting ballons.  
