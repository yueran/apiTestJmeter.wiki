This page gives a simple example of how we setup an API test plan with JMeter.

Now, let's begin with a simple task- build a test plan for one API test.
Test Prerequisites

Before we started, please check the following items and make sure we have everything ready. 

    A computer to run the test.(Windows 7 or Windows Server 2008）with:
        JMeter with external jar(java-json.jar etc)

Pleas download JMeter to your desktop. (https://jmeter.apache.org/download_jmeter.cgi)

You need to copy this JMeter directory onto your test computer. 

Have your application setup and api ready for testing. 

# Test Setup
##  Start JMeter

To start JMeter, browse to Jmeter install directory, find the jmeter.bat file in bin directory and double click it.


## Build a RESTful API Test Plan

### 1. Create a Thread Group

    Selecting the Test Plan, clicking your right mouse button and select 'Add' -> Threads(Users) -> Thread Group
    Give a Thread Group name 
    Thread Properties:

    Number of Threads (users): 1
    Ramp-Up Period (in seconds): 1
    Loop Count: 1

 Note: although JMeter can be used for various kind of load test and performance test, for the API test it is not wise to have large number of Threads. Here, we just keep it to be 1.

 ### 2. Setup header "Content-Type" to "application/json"

Right click the thread group you just created in step 1 and select 'Add' -> 'Config Element' -> 'HTTP Header Manager'. And setup the header "Content-Type" to "application/json" as shown below:

### 3. Create a HTTP request sampler

 Right click the thread group and select 'Add' -> 'Sampler' -> 'HTTP Request'. Make sure:

    HTTP Request Method is 'POST'
    Server Name or IP is the test server name/ip
    Port Number
    Path: /yourProjectPath/json-rpc-api-call 
    Add Json request in the Parameters value with the following lines:

{

    "id": "example-list",

    "method": "example-list",

    "params":{

        

    },

    "jsonrpc":"2.0"

}



### 4. Add a Listener to View the test results

Right click the thread group and select 'Add' -> 'Listener' -> 'View Results Tree'. Make sure to change the Response data format to JSON.


 ### 5. Run the test

Click the green Start button to run the test. For troubleshooting, you can open the log Viewer by check the 'Log Viewer'  in 'Options'.

Below shows the test results of our test. And it looks successfully response from the json request!



### 6. Save the test

First, create your jmeter project folder to store the test plan and we will put other stuff in that folder as well later.

Click the Save button to save the test plan into the folder that you just created.
 What can be improved about this test plan?

We have successfully designed one test case within the test plan for 'ingest-list', now it is a very good time to think about what we can do to improve the test plan? Here I write few scenarios:

     Besides this 'name-list', you have 50 other APIs need to be tested. And you created 50 HTTP Requests with server ip: 10.7.aaa.aaa, port number 8888, and path /blablabla/blabla. Now you can not use server 10.7.aaa.aaa for testing, and you have to change it to 10.7.bbb.bbb. So you change all the server ip in all the 50 HTTP Requests from 10.7.aaa.aaa to 10.7.bbb.bbb. After you just finishing chanigng it, you found that there is a typo in the server ip, it is not 10.7.bbb.bbb, but 10.7.bbb.ccc, so you change the 50 HTTP Requests to 10.7.bbb.ccc again.....How about we setup and import global variables from a CSV file, so that you just need to change one place instead of changing 50 places every time..Oh wait, if you have 20 test cases for each API, then you have to change 1000 places!


Now, let's talk about how to setup and import global variables from a CSV file.