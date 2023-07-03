## Home Screen
![Home Screen](./img/main_screen_overview.png)  
The Home Screen of the application is divided into two parts:
1. The top part shows all Race Days and their summaries
2. The bottom part displays summaries of all Races within the Race Day selected in the top part

### Home Screen Navigation
![Home Screen Navigation](./img/main_screen_buttons.png)  
The Home Screen has three buttons:
1. Create Race Day - allows for creation of a [new Race Days](#create-race-day) (always enabled)
2. Create New Race - allows for creation of a [new Races](#create-race) (enabled if any Race Day is selected)
3. Display Race - navigates to the [Race View](#race-view) for the selected Race (enabled if Race is selected)

### Create Race Day
![New Race Day Screen](./img/new_race_day.png)  
To create a new Race Day, the following information needs to be entered:
1. The Name of the Race Day
2. The Sign Up fee, payable by each participant
3. The Total Lap Distance in kilometers
4. The Estimated Petrol Cost per lap in GBP

In addition, the screen contains two buttons:
1. Create - (5)
   - enabled if all fields are filled in with correct values
   - creates the Race Day and navigates back to the [Home Screen](#home-screen)
2. Cancel - (6)
   - no details are saved
   - navigates back to the [Home Screen](#home-screen)

### Create Race
![Create Race](./img/create_race.png)  
All information that is required to create a new Race is the Date of the Race.
Once a date is selected and the "Confirm" button click, the application 
will navigate to the [Race View](#race-view) of the newly created Race.  

Clicking on the "Cancel" button, will navigate back to the [Home Screen](#home-screen).

### Race View
![Race View](./img/race_view.png)  
The Race View, can be divided into three parts:
1. [Race summary](#race-summary)
2. [Racers](#racers)
3. [Navigation and Race controls](#navigation-and-race-controls)

#### Race Summary
![Race Summary](./img/race_view_summary.png)  
The Race Summary part of the screen displays the following information:
1. The name of the Race Day
2. The Race Day Record Lap Time - this is the best Lap Time within all the Races held under the Race Day
3. The Current Race Best Lap Time - this is the best Lap Time within the current Race
4. The Current Race profit - this is recalculated every time a Racer completes a lap
5. The "New Record" indicator - not visible by default, only shown if the Current Race Best Time (3) is 
less than the Race Day Record Lap Time (2)

#### Racers
![Racers](./img/race_view_racers.png)  
This part of the screen displays a banner with information and controls for each racer participating in the Race.  
The banner contains the following information:
1. The Racer's race number
2. The Racer's name and age
3. The Racer's best lap time
4. The Racer's average speed in MPH
5. The total number of laps completed by the Racer
6. The current lap time of the Racer
7. [Timer controls](#timer-controls)
8. A toggle button to show/hide all the Racer's laps
9. A button to delete a Lap

##### Timer Controls
The following controls are available for each Racer:
1. Start ![Start](./img/go.png) - starts the timer for the Racer
2. Stop ![Stop](./img/finish-flag.png) - stops the timer for the Racer
3. Capture ![Capture](./img/timer.png) - captures the current lap time for the Racer

_Note: Buttons visibility changes depending on whether the Racer has already started the Race._

#### Navigation and Race Controls
![Race View Navigation](./img/race_view_nav.png)  
The Navigation part of the screen contains four buttons:
1. Back - navigates back to the [Home Screen](#home-screen)
2. Add Racer - navigates to the [Add Racer](#add-racer) screen
3. Start All - starts timers for all Racers that are not yet started
4. Stop All - stops timer for all Racers that are still in the race

### Add Racer
![Add Racer](./img/add_racer.png)  
The Add Racer screen contains the following three sub-screens:
1. All Racers
   - this section contains all known Racers, that ever participated in any Race Day
   - Racers who are already participating in the Race are not shown
   - Racers can be selected by clicking on the row (multiple selection is possible)
   - the button at the bottom of the section will add selected Racers to the current Race
2. Racers in Race
   - this section contains Racers participating in the current Race
   - Racers can be selected by clicking on the row (multiple selection is possible)
   - the button at the bottom of the section will remove Racers from the Race
   - the removed Racers can be re-added by selecting them in the "All Racers" section
3. Create New Racer
   - this section allows for creation of a new Racer
   - the Racers name and age are required