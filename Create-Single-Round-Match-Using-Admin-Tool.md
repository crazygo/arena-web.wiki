## Creating a contest
1. Run `admin.bat` for Windows or `admin.sh` for Others. Or through Java Web Start using http://tc.cloud.topcoder.com/contest/arena/ContestAdminToolProd.jnlp. You may meet Java Security problem, please follow https://www.java.com/en/download/help/java_blocked.xml to add http://tc.cloud.topcoder.com to the Exception Site list.

Uncheck `Use SSL`, login as **_heffan/password_**.

[[tutorials/srm-admintool/admin_client_login.PNG | image ]]

2. Click `"Actions" -> "Contest Management..."` in the menu.Then click `Add` button. 

[[tutorials/srm-admintool/action_contest_mgmnt.PNG | image ]]

3. Enter any name on the `Name` field. Then click `Apply`.
 
[[tutorials/srm-admintool/add_contest.PNG | image ]]

4. The `Rounds` button will then be enabled, click it to open the `Round Selection` window.  
   Click `Add` and another window will open.  
   On the new window fill the `Name` and `Short Name` fields.  
   Change the `Type` to `Single Round Match`.  
   Unless this is specifically necessary for your test, you can leave, Registration Limit and Invitational at default values `1024` and `No`, and click `Apply`

[[tutorials/srm-admintool/add_round.PNG | image ]]

5. The other buttons will now be enabled. Click the `Segments` button. On `Round Segments` window:

 1. Change `Registration Start` date and `Coding Start` date.
 2. Set the time for each date.
 3. Change `Registration Length` and `Coding Length`.
 4. Change `Intermission Length` and `Challenge Length`.
 5. Click `OK` button.

 You can adjust the above values according to your situation
 
[[tutorials/srm-admintool/round_segments.PNG | image ]]

6. Click the `Problems` button, on the `Round Problem Frame` window:

 1. Select the problem we created before and click the `Assign` button.
 2. Select the `Division`.  
[[tutorials/srm-admintool/round_problem_set_division.PNG | image ]]

7. Double click on the assigned problem, another window will open, Change the `Difficulty` and `Points`.

[[tutorials/srm-admintool/problem_components_change_diff_pnts.PNG | image ]]

8. Click `Languages`, Choose `Select Languages` and check all Languages:
 
[[tutorials/srm-admintool/round_select_languages.PNG | image ]]

9. Now press `Room assignment algorithm`, click `OK` to set room assign algorithm.
 
[[tutorials/srm-admintool/round_room_assignment.PNG | image ]]

   Other settings (`Survey`, `Questions`, `Languages`, `Event`) can be left untouched, unless you specifically need them for your test match.

   Click `OK` on all the open windows, then close everything until you go back to the Main Window of the app.

   Now if you want to adjust the Time Limit or Memory Limit , you must do here before load round contest

10. Now use File -> Load Round Access and select the round you just created. Wait for `Change round successful` message. Press `OK`.

## Running the contest

1. Click `"File" -> "Load Round access..."` in the menu.
2. Select the newly created contest then click `Select`. A message will appear saying `Change round successful`. Press `OK`.
3. In the main menu, click `"Run contest" -> "Before contest" -> "Set Round Terms..."`. Click `OK`.

[[tutorials/srm-admintool/set_round_terms.PNG | image ]]

4. Use `"Run contest"` -> `"Before contest"` -> `"Load round"`, click Yes