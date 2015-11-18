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
- Added Text field on Dashboard. Fill in a 2 character code and press `Request` button
    - 'lg' to get a example login token
    - 'rg' to get a example of duplicate register message
    - 'pf' to get a example Professor data
