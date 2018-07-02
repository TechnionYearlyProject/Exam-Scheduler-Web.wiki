# Overview
Here we will explain which files handles the components displayed in our GUI.
Most of the components are taken from different libraries, and are customly handled to match perfecly with our theme.
We wanted to make our GUI as intuitive as possible, we achieved that by showing all the main data for the purpose of the scheduling algorithm in on screen. all other input will come from Modals or Popovers.

# Libraries Used
Bootstrap, Popper, Jquery, Popper, DataTable, DatePicker, html2canvas.

# Project Frontend Files
### cnflcts_mdl.html
handles course conflicts modal. triggred when you click on the conflict button in each course.

### crs_mng_mdl.html 
handles course managment modal. triggred from Admin user, when you prees Manage --> Courses.

### datatable.css + datatable.html
handles Datatable of the courses in main window. Uses DataTable library.

### download_modal.html
handles cloud download modal. triggred when you press Cloud --> Download.

### edit_email.html 
handles email change modal. triggred when you press User --> Change Password

### fcl_mng_mdl.html 
handles faculty managment modal. triggred from Admin user, when you prees Manage --> Faculties.

### login.html + logout.html
handles login page.

### moed.css + moed_a.html + moed_b.html
handles Moed A + B schedules. the schedules that are appearing in main screen.

### scheduler.html -
main html file, loads all the rest of htmls. 

### sem_mng_mdl.html  
handles semester managment modal. triggred from Admin user, when you prees Manage --> Semesters.

### styles.css 
main css file, iclude majority of css design for out GUI elements.

### toolbar.css + toolbar.html
handles toolbar in main window.

### upload_modal.html 
handles cloud upload modal. triggred when you press Cloud --> Upload.

### funcs.js 
contains function that are essential from several different html files.

 

