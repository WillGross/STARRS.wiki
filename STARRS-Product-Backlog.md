**Sprint 1:**
* Make the site default to an https:// connection
* Integrate the Colby Wordpress theme
* Create all of the tables needed for the new database

**All Tasks:**

* Refactor code so that reused html segments are referenced, not duplicated
* Refactor code so all global variables are stored in a logical and centralized file, scalable with changes to the system (fed by database)

* Refactor all current queries to function with the new database design
* Refactor all current queries to use PDO patterns 
* Retest software to check for bugs with new implementation or transitional issues.
* Create a .sql file that can be used to initialize the new database design
* Remove obsolete tables from database
* Add a module on the front page of STARRS that clearly shows whether or not the Jitney is running. Must be linked to Jitney to change automatically instead of manually.
* Fix tracking map so that it accurately displays where the Colby Shuttle is, where it’s going, and how far it is from it’s destination.
* Add Jitney tracking capability to map.
* Make the database handle additional vehicles in a way that allows vehicles to be tracked individually.
* Create a simple way to add or remove security personnel and give them the proper credentials.
* Implement Colby’s user authentication system
* Grant database access to security 
* Grant security editing privileges to dispatch page
* Deny students access to the database and editing capabilities for the dispatch page
* Create an intuitive UI for security to easily view jitney ridership data
* Expand UI to include shuttle ridership data
* Expand UI to include maintenance status of each jitney vehicle
* Expand UI to allow security to edit the driver schedule 
* Expand UI to allow security to edit the drivers
* Expand UI to allow security to edit the fleet information
* Make Jitney data easy to access in current format
* Consult with ITS on cyber security
* Add vehicle information to database
* Help security input driver information
* integrate tablet/hotspot gps