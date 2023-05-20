**WARNING: Before proceeding, ensure the preparation work has been completed (see [Preparation](https://github.com/magalhaesjr/NVC-Scheduler/wiki/Preparation-for-Schedule-Creation))**

After installing the application ([see installation](https://github.com/magalhaesjr/NVC-Scheduler/wiki#installation-on-windows)), start up the app. The creation of the schedule involves 5 steps
1. Choose a template
2. Select your play dates
3. Fill in team info
4. Assign team numbers
5. Final review and saving
6. Upload the schedule

## Choose a template

The first page contains information about all templates you can choose from. The table contains the following fields
- `Title` : the name of the template
- `Teams` : the number of teams in the league
- `Weeks` : the number of weeks in the schedule
- `Courts` : the number of courts the schedule requires
- `Byes` : the number of byes each team will have
- `Description` : a general description of the template

You select a template by clicking on the appropriate `CHOOSE` button. 

**NOTE: You can also filter the available templates by the number of teams in your league (see image below)** 

Select `NEXT` to move on to the next step

![Choose-a-template](https://github.com/magalhaesjr/NVC-Scheduler/assets/46544694/ef8e8034-9115-417f-aad1-5a8a44c15d50)

## Select your play dates

- Select the start date for your league
  - You can manually enter it or select it using the calendar widget
- Blackouts can be toggled on and off using the `ADD - REMOVE` buttons on the left side of the screen
- Select `NEXT` when complete
 
![select_play_dates](https://github.com/magalhaesjr/NVC-Scheduler/assets/46544694/6676a66f-5a16-4d45-b738-a73db0feec3b)

## Fill in team info

- Select `IMPORT CSV` to import the data you exported in [Preparation](https://github.com/magalhaesjr/NVC-Scheduler/wiki/Preparation-for-Schedule-Creation#export-ids)
- You may also manually enter team names and the team IDs
  - **WARNING: If you enter these manually, the inputs must exactly match IDs on the website, or else you will have lots of issues later**
- Select `NEXT` when complete

![input_team_info](https://github.com/magalhaesjr/NVC-Scheduler/assets/46544694/8b3c5493-8e23-4f9c-b1ae-1dee9a7bc2b8)

## Assign team numbers

- You may assign each team a number to accommodate bye requests
- Team numbers will automatically swap as they are selected
- Select `NEXT` when complete

**NOTE: There is a feature request to display the bye dates on this page to make assignment easier**

## Final preview

The final page allows you to see the play weeks, blackouts, and byes for the season. You can go back to any previous step by using the navigation pane at the top (see image).
![finalize](https://github.com/magalhaesjr/NVC-Scheduler/assets/46544694/b0083a0a-d1c7-4036-9cf7-86ca1ef7eb0d)

When you are satisfied, select "FINISH" and save the output files (there will be a schedule and a `byeTable` file)

## Upload the schedule 

- Go to the schedule upload page in the back-end of the website [Schedule Upload](https://newportvolleyballclub.sportngin.com/schedule_import)
- Select `browse` and then choose the schedule (not the byeTable) to upload
- Select `IMPORT SCHEDULE`


**WARNING: NEVER SELECT `Replace all previously uploaded events` BOX. THIS WILL ERASE ALL UPLOADED SCHEDULES FOR THE SEASON!!!**


![upload](https://github.com/magalhaesjr/NVC-Scheduler/assets/46544694/0acd30a1-1590-4be4-9c2b-4765af009028)






