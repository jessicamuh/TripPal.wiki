> You have a forecast of how many story points your team can complete during this sprint. Your forecast is based on the Yesterday's Weather forecasting pattern. The forecast along with its rationale are documented in your git’s repo.

Our story points can be viewed in our Backlog: 
https://dev.azure.com/jmuh/TripPal/_sprints/backlog/TripPal%20Team/TripPal/Sprint%201

> You decomposed stories into tasks. The tasks are clearly listed in your sprint backlog.

Our stories have been made into tasks and have been assigned to a team member, can be viewed here: https://dev.azure.com/jmuh/TripPal/_sprints/backlog/TripPal%20Team/TripPal/Sprint%201

> Your sprint backlog, including both stories and tasks, is represented in a kanban board. The kanban board, or a URL of the kanban board (from your online management tool), is documented in your git’s repo. I should be able to view the board.
[Update your sprint backlog task board. Make sure the URL or images are available in your git’s repo].

Our Azure Board link: https://dev.azure.com/jmuh/TripPal/_boards/board/t/TripPal%20Team/Issues

> You have a sprint burndown chart. On the x-axis, you display time markers in units of 1 day. On the y-axis, you display story points remaining to get done. There is a linear curve descending from left to right; the leftmost point of the curve is number of story points in your sprint at sprint day 1; the rightmost point is 0 story points remaining on the last day of the sprint. The burndown chart, or the URL of the burndown chart (from your online management tool), is documented in your git’s repo. I should be able to view the burndown chart.
[Update your burndown chart. Make sure the URL or images are available in your git’s repo.]

Burndown Chart located: https://github.com/jessicamuh/TripPal/blob/main/documentation/burndowngraph.png

> You have conducted multiple Daily Scrums. You have evidence of at least one daily scrum documented in your git’s repo, should cover the following three items:
-What did you do in the last 24 hours that helped the Development Team meet the Sprint Goal? Annotate your team's response so it's clear which team members did which activities.
-What will you do in the next 24 hours to help the Development Team meet the Sprint Goal? Annotate your team's response so it's clear which team members plan to do which activities.
-Do you see any impediment that prevents you or the Development Team from meeting the Sprint Goal? What are the impediments? What is your impediment removal plan?

Daily Scrum Evidence: 

https://github.com/jessicamuh/TripPal/blob/main/documentation/Screenshot%202022-05-03%20100336.png

https://github.com/jessicamuh/TripPal/blob/main/documentation/Screenshot%202022-05-03%20100355.png

> There is evidence that you paired or mobbed on your code. The evidence could be a photo or video of your team working together, or it could be some other kind of evidence. The evidence is included in your git’s repo.

Evidence that the team has mobbed on code: https://github.com/jessicamuh/TripPal/blob/main/documentation/Screenshot%20(115).png

> There is evidence that you are building your product test-first. There are at least 2 BDD / A-TDD test in your test suite (at least 1 new one this sprint), and it passes. There are at least 20 unit tests in your test suite (at least 10 new unit tests this sprint), and they all pass.

16 new unit tests were executed, 12 passed: https://github.com/jessicamuh/TripPal/blob/main/documentation/unittests_0430.png

Unit tests are located: https://github.com/jessicamuh/TripPal/blob/frontend_projects/src/app/signup/aboutme/aboutme.component.ts

https://github.com/jessicamuh/TripPal/blob/frontend_projects/src/app/signup/children/children.component.ts

https://github.com/jessicamuh/TripPal/blob/frontend_projects/src/app/signup/credentials/credentials.component.ts

> Your team conducts a Sprint Review. There should be an evidence to that.

Daily Scrum Evidence: https://github.com/jessicamuh/TripPal/blob/main/documentation/Scrum%20Meetings%20weeks%204.18_4.30.png

> You have a Continuous Integration (CI) system running in your project. The CI system automatically builds your code every time you merge to master. The CI system executes your tests every time it builds the code. Your rationale for the CI tool used (i.e., why did you use this CI tool?) is clearly documented in your git repo, plus the evidence/link is included in your git’s repo.
Optional: You have a Continuous Deployment system running. The CD system deploys your software to a production-like environment. The CD system executes additional tests of your software in the production-like environment. The CD system deploys your software to a live production environment. Your live production environment works properly. The evidence/link is included in your git’s repo.

CI Tool we used was Azure Pipelines. 

Integration link: https://github.com/jessicamuh/TripPal/blob/frontend_projects/src/app/services/.github/workflows/integration.yml

* Integration workflow : works when we  make a pull request , we want to run the job of building and running the test. 

* How does it work, it only works when we make a pull request : build  successful ( create and merge the branch will trigger the build ) All tests passed.

* Here are the steps : 1. checkout into the branch (main branch into the new branch) 2. Set  up node into Umbutu servers that is un in GitHub (we specify the node version)

* To install all the dependencies which we enter 'run rpm' and 'run npm run build'(to run the build)

> Your product increment is working software—the completed stories in this sprint must be reflected in the application/product (in form of features) and ready to show to your customer. A link to your work-in-progress application should be documented in your git’s repo.

How to Run the Back End : Spring Boot Rest API ( Java)


* Download java 11 or above : check the version from command line with java –version

* Download maven : check the installation with command mvn –version from command line.

* Download mysql : check the installation with command ; mysql –version from command line.

* Create a mysql user after a successful connection with the root user.

* To connect to mysql : mysql -u root -p  (password created during installation )

* To create new user after connection : create user ‘username’@’localhost’ identified by ‘password’ ;   (replace username and password with your own)

* Grand the new user permission: grand all privileges on *.* to ‘username’@’localhost’ with grant option. ( replace username with that you created)

* Exit mysql and reconnect to check if the new user can connect and create a database: myslq -u username -p 

* Create the database : create database trippal (trippal is database name. Any name will work ) 

* After creating the database and successful connection, create a file in the home directory called application.prod.properties (this is needed to load all the configurations concerning Spring boot connection to the database. Spring Boot will load all the configurations and the properties from the file. 

* Insert these data in the application.prod.properties

* * spring.jpa.hibernate.ddl-auto=create
* * spring.datasource.url=jdbc:mysql://${MYSQL_HOST:localhost}:3306/databasename(replace database with the name of the database you created)l
* * spring.datasource.username=username  ( replace username with the created username) 
* * spring.datasource.password= password ( replace password with the one created during the create of the user )
* * spring.jpa.show-sql: true
* * spring.jpa.properties.hibernate.format_sql=true
* * spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
* * aws.access.key= "will be sent if needed to run the app for connection to aws s3 for image storage"
* * aws.secret.key = "will be sent if needed to run the app for connection to aws s3 for image storage"
* * s3.region.name=us-east-2
* * s3.bucket.name=”will be sent if needed to run the app for connection to aws s3 for image storage”


* Clone the backend from github: with git clone command  and run it with Intelij Idea ( for better experience) . Before running the app , run this command : mvn clean install. 


How to Run the Front End: Angular 

* Install node : version 12 and above are all fine . Check installation with command : node –version

* Install angular cli (command line interface)  with command : npm install -g @angular/cli . Check installation with command : ng –version. 

* Clone the front end from github with: git clone outgitrepo.git and run it with any IDE of your choice ( suggest visual studio ). After installation, run: npm install ( To install all dependencies). 

* Open the app in terminal ( or command line ) or IDE and run : ng serve -o . This will open the frontend in your default browser. 

