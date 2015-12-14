# Change log
## v0.5.0
**2015-11-11 19:24:45**
- New app icon
- Added tint color for buttons, navigation bar, tool bar, tab bar
- Show login screen on first app launch
- Display information of user on dashboard (for development purpose)
- On dashboard, added Reset button. Will reset user login/register (for development purpose)
- On dashboard, added Gotolast button. Tapping it takes you to the last tab.(for development purpose)
- On dashboard, added remove tab button (for development purpose)
- Added validation for login, and if passed the validation will go to dashboard
- Added Student Registration page (2 pages)
- Added image picker for registration page

## v0.6
**2015-11-17**

- New screen student Check In
- New screen student manage course
- New screen student add course
- Added Login function (be able to connect to the server)
- Validate student registration form before submit
- Validate professor registration form before submit
    - validates email address @itu.edu for professors
    - validates email address @student.itu.edu for students(will change to students.itu.edu in next version) 


### Testing
- Text field on Dashboard
    - 'lg' to get a example login token
    - 'rg' to get a example of duplicate register message
    - 'pf' to get a example Professor data


## v0.7
**2015-11-23**

- Fixed Student Check In screen UI misplacement on compact screens
- Fixed student email validation rule. Check for **`students.itu.edu`**
- In registration form(s/p), now keyboard stays when scrolling the form
- Add class form: Added keyboard action, go to next when hit return
- Redesigned Add Course Screen
- Added Add/Edit course function, can select dates, time slots
- Added [i] button on login screen
    - quick login into test1001@itu.edu account
- Added switch role button
    - After switch, kill the app and relaunch to see tab bar changes
- Reset button, changed to icon
- Picking user role in action sheet instead of a separate screen
- Register forms redesigned to use the same design as Add Course form


#### known issue
- no validation for day of week / select dates
- implement multiple-date picker
- Registration Forms won't scroll according to text fields focus
- Keyboard blocking date picker in Add Course Screen

## v0.8
**2015-11-25**
### FIXED
- login with valid email with invalid password will not crash now 
- remove weekends(Sat, Sun) options from add/edit course screen
- Registration forms are able to scroll freely
- Keyboard blocking date picker in Add Course Screen

### Added
- Save Course on Add/Edit

## v0.9
**2015-12-07**

### Added

- Student add course and delete coruse
- GPS on check in page
- record/play audio on check in page 

For testing

- `Tabs` button, to toggle tabs testing(show all tabs for both roles)
- `Course` button, add / remove fake course data

## v0.9
**2015-12-07**

### Dashboard
- added greeting message
- added the chart of attendance data

## Course List
- in row-swipe menu, added button for generating report and manual attendance

### Recording
- Check in page, hold the button to record, 10 sec maximum, release early will stop early.

For testing
- the last tab called `Feature` is the debug tab