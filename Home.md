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

Rest API's available in the service:

1. Register the account:
    Request URL: "http://localhost:8080/tutorial/rest/payments/register"
    Request Method: POST
    Content-Type: application/json
    Authorization: Not Needed
    Payload format: 
      {
        "userId": "3",
        "name": "sai12345",
        "balance": "400"
      }
2. Get the Account details given account id:
    Request URL: "http://localhost:8080/tutorial/rest/payments/accountdetails/{AccountId}"
    Request Method: GET
    Content-Type: NA
    Authorization: Not Needed
    Payload: NA
3. Get all the Accounts registers:
    Request URL: "http://localhost:8080/tutorial/rest/payments/existingusers"
    Request Method: GET
    Content-Type: NA
    Authorization: Not Needed
    Payload: NA
4. Credit into particular Account given account id and amount:
    Request URL: "http://localhost:8080/tutorial/rest/payments/credit/{AccountId}"
    Request Method: POST
    Content-Type: application/json
    Authorization: Not Needed
    Payload format: 
      {
        "amount":"200"
      }
5. Debit from particular Account given account id and amount:  
    Request URL: "http://localhost:8080/tutorial/rest/payments/debit/{AccountId}"
    Request Method: POST
    Content-Type: application/json
    Authorization: Not Needed
    Payload format: 
      {
        "amount":"200"
      }
6. Deregister a particular Account:
    Request URL: "http://localhost:8080/tutorial/rest/payments/delete/{AccountId}"
    Request Method: GET
    Content-Type: NA
    Authorization: Not Needed
    Payload: NA
7. Dergister all the Accounts:
    Request URL: "http://localhost:8080/tutorial/rest/payments/deleteall"
    Request Method: GET
    Content-Type: NA
    Authorization: Not Needed
    Payload: NA
    
8. Transfer money from one Account to another: 
    Request URL: "http://localhost:8080/tutorial/rest/payments/debit/{AccountId}"
    Request Method: POST
    Content-Type: application/json
    Authorization: Not Needed
    Payload format: 
      {
        "fromAcc": "1",
        "toAcc": "3",
        "amount": "200"
      }
      