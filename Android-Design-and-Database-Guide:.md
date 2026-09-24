Android Design and Database Guide:  
 Introduction
     Android applications need to store data so it can be retrieved later by users. There are numerous types of data storage such as databases, files and preferences. Room persistence library is used for Android documentation when dealing with structured local database storage. SQLite/Room concepts, cloud resources such as Google Cloud can support application development, wireframes and basic database concepts will be introduced in this guide. 

First Step. Application with a wireframe is planned.
Developers will determine what information is needed for the application before the database is built. My incident Report consists of Date/Time, Individuals involved, Location, Description of the incident, Staff action and Reporter. The Wireframe will determine where the fields appear. 
-	Screen 1, which is the home screen, will consist of New Report, View Report and Search Reports.
-	Screen 2 is the New Report screen and consists of Date/Time/ Location, Individuals Involved, Action Taken, Reporter, Description and Save Button.
-	Screen 3 Is the view Reports which consist of Location, Date, Edit, Report Number and View Details.

Second Step. Database Structure.
My Incident Report App table includes
Incident Reports, Report ID, Individuals Involved, Date of Incident, Time of Incident, Location, Description, Reporter and Action Taken
Information about the reports is presented in columns. 

Third Step. Four Basic Operations in Database Applications
-	Create new report
-	Read displays the new report created
-	Update existing reports
-	Delete reports when no longer have use

Fourth Step SQLite and Room
When working with structured local data Developers are encouraged to use Room because it minimizes repetitive database codes and during the time to compile, it will check the SQL queries. 

Fifth Step Database to the App Screens Connection.
Saved data is transferred to the database and when view reports is selected the process works in the opposite direction so the information can be viewed by the user. 

Sixth Step Testing.
When applications are updated, the information saved must remain accurate. 
Developers should test:
-	The app closes
-	App saves
-	Report edits
-	Report can be searched
-	App reopens
-	Report deletes
-	Retrieve the report
-	Confirm that information remains correct

Xia, V. (2017, April 7). A beginner’s guide—What is wireframe in software development? Medium. [Medium](https://medium.com/%40Vincentxia77/a-beginners-guide-what-is-wireframe-in-software-development-60a5ab02212b)

Mbano, U. (2022, April 12). Android Room versus SQLite—Which is best? Medium.

EWSolutions. (2026, June 15). Foundations of database operations. [https://www.ewsolutions.com/foundations-database-operations/](https://www.ewsolutions.com/foundations-database-operations/?utm_source=chatgpt.com)

WeWeb. (n.d.). Understanding database structure. WeWeb Documentation. [https://docs.weweb.io/web-development-basics/understanding-database-structure.html](https://docs.weweb.io/web-development-basics/understanding-database-structure.html?utm_source=chatgpt.com)