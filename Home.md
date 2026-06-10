# About 3-PL
3-PL is a python customTkinter application designed for organisations such as universities/schools to track and monitor usage of 3D printers. This application functions as a digital logbook where users enter information about their print job every time they use a 3D printer. The application can also store information about the printers and filament materials available for use that can be selected from when making a log entry. This thus gives organisations greater traceability and accountability over the use of their 3D printers.

3-PL features secure login access that requires individuals to enter their ID and password before they are given access to the dashboard. An authorisation system has also been implemented that restricts features to specific access levels. Administrators are able to choose/edit the level of access that each user is given.

**Access levels and authorised actions are detailed below:**

|Access Level|Label|Authorised Actions|
| :---: |---| --- |
| 5 | Admin | can create accounts and authorise users |
| 4 | Senior Employee | can view all accounts, add new printers and materials |
| 3 | Qualified Employees/Students | can view logs |
| 2 | Unqualified Employees/Students | can add logs |
| 1 | Guest | can only view materials and printers |