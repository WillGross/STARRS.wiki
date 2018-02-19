**Sprint 0:**

**All Tasks:**
* Make the site default to an https:// connection
* Refactor code so that reused html segments are referenced, not duplicated
* Refactor code so all global variables are stored in a logical and centralized file, scalable with changes to the system (fed by database)
* Integrate the colby wordpress theme
* Create all of the tables needed for the new database
* Refactor all current queries to function with the new database design
* Refactor all current queries to use PDO patterns 
* Retest software to check for bugs with new implementation or transitional issues.
* Create a .sql file that can be used to initialize the new database design
* Remove obsolete tables from database
* Add a module on the front page of STARRS that clearly shows whether or not the Jitney is running. Must be linked to Jitney to change automatically instead of manually.
* Fix tracking map so that it accurately displays where the Colby Shuttle is, where it’s going, and how far it is from it’s destination.
* Add Jitney tracking capability to map.
* Transform database into a system that makes inputs and outputs easy and fast to account for new/deleted drivers, additional cars.
* Make the database handle additional vehicles in a way that allows vehicles to be tracked individually.
* Adjust database to allow for quick and easy changes in the Jitney driver schedule.
* Create a simple way to add or remove security personnel and give them the proper credentials.
* Implement Colby’s user authentication system
* Grant database access to security 
* Grant editing privileges for the ride request queue to security
* Deny students access to the database and editing capabilities for the ride request queue 
* Create an intuitive UI for security to easily view jitney request data
* Expand UI to include jitney data from completed rides (time and location stamps)
* Expand UI to include maintenance status of each jitney vehicle
* Make database easily updatable so ITS can add/remove vehicles (modify the database)
* Make Jitney data easy to access in current format
* Implement Colby login system or route user through Colby authentication
* Make use of these permissions to account for three different kinds of users: students, student drivers, and security/ITS admins
* Ensure students may only make requests, may not edit existing requests, and do not have any access to the jitney database or the driver schedule (with names)
* Ensure student drivers may update the request queue without altering the contents of the requests and may report jitney data without directly editing the database; otherwise their permissions should be the same as students
* Ensure security/ITS admins have access to any and all administration tools available, namely: editing the ride request queue, editing, updating, and accessing the jitney database and rider schedule
* Add latest jitney data to the database
* Record the license plate numbers of the jitney and the shuttle