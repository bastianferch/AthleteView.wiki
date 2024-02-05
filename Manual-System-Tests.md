# List of Test Runs
* [18.12.2023](https://github.com/bastianferch/AthleteView/wiki/18_12_23)
* [15.01.2024](https://github.com/bastianferch/AthleteView/wiki/15_01_24)
* [28.01.2024](https://github.com/bastianferch/AthleteView/wiki/28_01_24)
* [29.01.2024](https://github.com/bastianferch/AthleteView/wiki/29_01_24)

# Test Case Table

| **Test Case ID:** | **Test Case Title:** | **Preconditions:** | **Actions**               | **Expected Results**    | **Type** |
|-------------------|----------------------|--------------------|---------------------------|-------------------------|----------|
|        1          | Register New User    | tester has an email address | go to register page -> input valid email address and valid data for all other fields -> click register -> confirm email adress | new user is created   | NC |
|        2          | Create Time Constraints  | User is logged in  | go to calendar page -> click edit time constraints ->  create one daily time constraint -> create one weekly time constraint -> move the newly created time constraint on the calendar to a different day |  new time constraints are created, the time constraints show up correctly (time and date) on the calendar  | NC |
|        3          | Create Activity as User     | User is logged in  | go to create activity page -> use the drag and drop and other input fields to create a new activity -> save the activity    | a new activity is created and saved correctly     | NC |
|        4          | Create Zone Groups        | User is logged in as athlete   | click profile icon in top right of the screen -> select Edit Zones from the menu -> Input the value 200 for Maximum Heart Rate and click Recalculate   | new zone groups are calculated and saved correctly |  NC |
| 5                 | Import Activity Data    |   User is logged in, Tester has activity data saved as .ifit file   |   click profile icon in top right of the screen -> select Import iFit from the menu -> select iFit file in Explorer -> import file |    activity data is imported correctly and saved in MongoDB   | NC |
| 6                 | Notification System    |   User is logged in, User has unread notifications |  click bell icon in top right of screen ->  notifications are displayed correctly in the container on the left side of the screen  | unread notifications are now saved as read notifications, the badge on the bell icon disappears  | NC |
| 7    				| Display Activity    |   User is logged in, activity created by user exists   |   navigate to activities list -> click on activity   |    activity is shown with correct values   | NC |
|         8         | Create Invalid User  |   None             |   go to register page ->  fill out register form -> enter current day as date of birth | User is not created, error message is displayed | EC |
| 9    				| Edit User Info       |  User is logged in  |   go to profile page -> change country and date of birth of user (to an earlier date) -> click update button | user profile is saved correctly   | NC |
| 10    | Edit User Info Invalid Data |  User is logged in  | go to profile page -> change date of birth to today -> click update |    user profile is not updated, error message is displayed   | EC |
| 11    | Create Invalid Time Constraint  |  User is logged in  | go to calendar page -> click edit time constraints -> select a time stamp for end time before start time -> click save  |  time constraint is not saved, error message is displayed  | EC |
| 12    | Create Invalid Zone Groups |  User is logged in  |   click profile icon in top right of the screen -> select Edit Zones from the menu -> Input the value 90 (or lower if already 90 or lower) for the upper bound for beats per minute for the first zone -> click save button   |  zones are not saved, error message is displayed   | EC |
| 13    | Garmin Api Mock: Health |   User is logged in. Run garmin mock server (`node ./garmin-mock/api`)   | Click profile icon in the top right of the screen -> "Mock Health Data" |   In the database a new `Health` entry should be persisted. In case it does not persist, check the logs. It might have given the day, which was persisted before.  | NC |
| 14    | CSP: Generate Schedule  |   Trainer is logged in.  | Click  Trainingsplan -> Switch through linked athletes -> assign trainigs to each athlete by drag and dropping (optionally tick box for "with trainer") -> "Generate Schedule" button|Popup "Scheduling started" -> (after <1m ) ->  Notification "Scheduling done", Scheduled activities should show in calender | NC |
| 15    | CSP: Generate Schedule timeout  |   Trainer is logged in.  | Click  Trainingsplan -> Switch through linked athletes -> assign trainigs to each athlete by drag and dropping (optionally tick box for "with trainer") -> "Generate Schedule" button| Popup "Scheduling started" -> (after >1m ) ->  Notification "Timeout occured"  | SC |
| 16    | CSP: reset plan  |   Trainer is logged in. Trainingsplan has already been created.   | Click  Trainingsplan -> Click "Reset Plan" in popup -> change assignment -> "Generate Schedule" button| (sched. sucessfull) ->  activities should upadte for trainer and athletes | NC |
| 17    | CSP: view plan  | Trainer is logged in. Trainingsplan has already been created.   | Click  Trainingsplan -> Click "View plan" in popup | "Supervised" tickbox inactive, cards become non-dragable, can still go through all athletes and view their planned activities  | NC |
| 18 | Preferences: change preferences | User is logged in | Click profile icon in the top right of the screen -> "Preferences" -> change every preference -> click "save" -> reopen "Preferences" | Preferences are saved correctly | NC |
| 19 | Comment on Activity with Trainer | Trainer is logged in. Athlete's Preferences are `Comments = Push`  | Go to Calendar -> select finished activity -> comment on it | Comment is displayed in activity. Athlete that owns activity received push notification for the comment. | NC |
| 20 | Comment on Activity with Athlete | Athlete is logged in. Trainers's Preferences are `Comments = Push`  | Go to Calendar -> select finished activity -> comment on it | Comment is displayed in activity. Trainer of this Athlete received push notification for the comment. | NC |
| 21 | Rate Activity with Trainer | Trainer is logged in. Athlete's Preferences are `Ratings = Push`  | Go to Calendar -> select finished activity -> rate it | Rating is displayed in activity, Success Message is displayed. Athlete that owns activity received push notification for the rating. | NC |
| 22 | Rate Activity with Athlete | Athlete is logged in. Trainers's Preferences are `Ratings = Push`  | Go to Calendar -> select finished activity -> rate it | Rating is displayed in activity, Success Message is displayed. Trainer of this Athlete received push notification for the rating. | NC |
| 23 | Notification: links | Trainer is logged in, actions of Testcase `20` (Rate Activity with Athlete) are executed  | Click on Notification Icon, Click on `show me` button of notification | User is redirected to activity that was rated rating. | NC |
| 24 | Notification: mark as read | Trainer is logged in and has a notification (logging in with a trainer should display an "Athlete Request" Notification anyway) | Click on Notification Icon, Close Notification Pane | No Badge on the Notification Icon anymore (no unread notifications) | NC |
| 25 | Notification: delete | Trainer is logged in and has a notification (logging in with a trainer should display an "Athlete Request" Notification anyway) | Click on Notification Icon, Click on Delete button of notification | Notification is gone, also when refreshing the page | NC |
| 26 | Notification: delete all | Trainer is logged in and has a notification(s) (logging in with a trainer should display an "Athlete Request" Notification anyway) | Click on Notification Icon, Click on `clear all` button | Notifications are gone, also when refreshing the page | NC |
| 27 | Register New User with trainer token | tester has an email address & run with profile datagen | go to http://localhost:4200/auth/registration/ABGVA -> input valid email address and valid data for all other fields -> click register -> confirm email adress -> login as trainer t@t | new request for accepting athlete exists | NC |
| 28 | Accept Athlete | t0@t exists and athlete request existent(profile datagen) |Login as t0@t -> open notifications -> click accept | message athlete successfully accepted shows | NC |
| 29 | Finished Activity displays correctly | `a@a` logged in, `7x(1km P2').fit` imported | Navigate to finished activity view | Map & Activity stats display correctly (no "no data"-labels), x-axis of graph aligns with activity-duration, 17 laps exist, planned activity is shown | NC |
| 30 | Finished Activity Graph displays correctly on mobile | as 27 | Navigate to finished activity view on mobile (< 600px width) | Graph should not show y-axis labels, only on legend + hover-tooltip | NC |
| 31 | No-Map-Data message shown | `a@a` logged in, `no-coords.fit` imported | view imported activity | Message "Could not load map" displayed to user instead of map, graph displays correctly | EC |
| 32 | Trainer cannot import iFit | `t@t` is logged in | Click on user-dropdown menu | Drop-down menu doesn't show option "Fit import" | SC |
| 33 | Calendar-view reflows on mobile | any user is logged in | Navigate to calendar view, rescale to mobile layout (<600px width) if not already | All buttons (week/month switch, prev/today/next) are accessible properly. | NC |
| 34 | Time-Constraint view reflows on mobile | `a@a` is logged in | Navigate to calendar view, rescale to mobile proportions if not already, click `Edit Time Constraints` | All items of the creation-menu are accessible and usable on mobile + desktop | NC |
| 35 | Create Activity: Add Interval/Step | User logged in, on create activity page | Create a new interval/step using the buttons | Interval/step should appear at the bottom of the list | NC |
| 36 | Create Activity: Delete Interval | User logged in, on create activity page | Delete interval using the button on the upper right hand side of an interval | Interval should disappear, together with its contents | NC |
| 37 | Create Activity: Delete nested step | User logged in, on create activity page | Delete step inside an interval | Only this step should disappear, everything else remains unchanged | NC |
| 38 | Create Activity: DragNDrop: Drag Step into interval | User logged in, on create activity page | Drag step into an interval using the dragNdrop handle | Step should remain in interval where it has been dropped | NC |
| 39 | Create Activity: DragNDrop: Drag interval into interval | User logged in, on create activity page, there are two intervals with nothing inside each | Drag one interval into the other interval using the dragNdrop handle | Intervals should nest | NC |
| 40 | Create Activity: DragNDrop: Drag interval into full interval | User logged in, on create activity page  | Drag intervals into each other s.t. there are three nested | should not work, maximum nesting limit is 2. Snackbar with error message should appear. | EC |
| 41 | Create Activity: DragNDrop: Drag interval into full interval | User logged in, on create activity page  | Drag intervals into each other s.t. there are three nested | should not work, maximum nesting limit is 2. Snackbar with error message should appear. | EC |
| 42 | Create Activity: Edit interval | User logged in, on create activity page  | Edit interval using pen-button and change number of repeats to 5 and click `save` | Number of repeats is now 5 | NC |
| 43 | Create Activity: Edit step | User logged in, on create activity page  | Edit step using pen-button and change distance/intensity-target/note and click `save` | changes should be displayed in step card | NC |
| 44 | Rate Limit: login: deactivation | User not logged in  | try to login 5 times with wrong password | should deactivate caller, no more logins possible for 15min. Snackbar with error message appears with every further login attempt. | EC |
| 45 | Rate Limit: login: reset counter | User not logged in  | try to login 3 times with wrong password, login successfully, log out | It should be possible to again try logging in 5 times (the previous 3 failed attempts were reset after successful login) | NC |
| 46 | Rate Limit: email | User not logged in  | try to reset your password via password recovery functionality on login screen twice in 1 minute | Second time should not work, snackbar with rate limit error message should appear | EC |
| 47  | Homepage displays data correctly for athletes  | datagen profile executed, `holger@weiler.com` is logged in  | go to homepage  |  activities are displayed in different color on calendar, upcoming activities shows data only if planned activites exist in the future, fitness graph displayed, stats displayed | NC |
| 48  | Homepage displays data correctly for trainers |  datagen profile executed, `boris@rauber.com` is logged in  | go to homepage  | activities are displayed in different color on calendar -> athlete name included in activites -> name of planned activities included in finished activities, upcoming activities shows data only if planned activites exist in the future, fitness graph displayed for athlete, stats displayed for athletes | NC |
| 49 | Planned Activites on Calendar  | as 48 |  go to homepage   |  planned activites do not show up if finished activies exist for them  | SC |


| [Test Case ID]    | [Test Case Title]    |   [Preconditions]   |   [Actions]              |    [Expected Results]   | [NC / EC / SC] |

## Test Results Template

Tester: `name` \
Date: `time` \
Commit: `hash`   

| **Test Case ID:** | **Expected Results**                | **Actual Results**                  | **Pass/Fail** |
|-------------------|-------------------------------------|-------------------------------------|---------------|
| [Test Case ID]    | [Expected Outcome]                  | [Observed Outcome]                  | [Pass/Fail]   |



## Tests

[18.12.23](./System Tests/18_12_23) \
[15.01.24](./System Tests/15_01_24) \
[28.01.24](./System Tests/28_01_24) \
[29.01.24](./System Tests/29_01_24) 
