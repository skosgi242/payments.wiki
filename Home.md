Welcome to the payments wiki!


In the project following frameworks were used.
1. Jersey framework for RESTful API's
2. H2 in memory database to store the User Accounts.
3. Apache Tomcat as the Server.
4. Maven as the build tool.

Steps to build and run the service:

1. Clone the code from git url.
2. Go to the folder with pom.xml
3. Run the following command- mvn clean install tomcat7:exec-war-only(This will generate the executable jar)
4. Go into target folder and run the jar to start the server with the command: java -jar executable.jar 

Use any Rest client(Postman) to use the Rest Api's.

