
JMeter variables are local to each thread. If you want the variable to be used for all threads you may need to set the variable globally. There are several ways to do that: 

1. You can create a User defined variables under the test plan.

While please note that if the same variable is defined by multiple elements, then the last one takes effect.

2. You can set the variables as jmeter properties in the jmeter.properties file

3. You can setup and import global variables from a CSV file. 

This page optimize the test plan example created from 'Setup a simple test' section and show you how to setup and import global variables from a csv file.


Testing Prerequisites

Have the test plan ready that you just created in 'setup a simple test' session.
Setup and import global variables from a CSV file
1. Download necessary jmeter-plugins

In order to use the feature of importing variables from csv file, you need a Jmeter plugin called Variables From CSV File, which is not initially in the JMeter application. The Variables From CSV File plugin is available in Extras Set of the Custom Plugins for Apache JMeter 

 To add the plugin into your Jmeter:

    Extract the Jmeter plugin to your test machine

    Copy the JMeterPlugins-Extras.jar to the /lib/ext/ folder of your Jmeter installation director










    Restart JMeter







                           


2. Create a CSV file 

Create a csv file somewhere in your jmeter project folder. Here I put it in the root of the jmeter project folder.

And put the following lines in it:

HOST$10.7.208.120

PORT$8080

PATH$/kencast-dcp/json-rpc-api-call

 Here, I name this csv file as conf.csv


3. Create Variables From CSV File Config Element

Right click the thread group and select 'Add' -> 'Config Element' -> jp@gc - Variables From CSV File

Put the conf.csv directory into the CSV File field

Type the symbol you use for separating the variable and the values in the 'Separator field. Here, we use '$'.

(Note: You need to select a separator that is most unlikely used in the variable and value field. For example, '.','-' might not be a good separator)

Click the 'Test CSV File' Button to verify that the variables are successfully read from the csv file into the Jmeter.


4. Replace the host, port and path values to variables in the HTTP Request

Now we can browse to the HTTP Request 'Demo1_Ingest-List', change change the Server Name, Port Number and Path from the values to the variables. 

Note: we use ${VARIABLE_NAME} to link to the variables.


5. Add Project root directory in the CSV file

We can put the project root directory in the CSV file as well.

PROJECT_ROOT$C:/Users/xxx/xxxx/apiTest


What can be improved about this test plan?  


Now we successfully import variables from a csv file. So when the IP have to change, you do not need to change 1000 places but just need to change 1 line in the csv file and all the test cases will be updated correctly. While it is not enough, considering the following scenarios:

    When you design the test cases for the 50 APIs, you found that in order to cover the boundary cases you need average 20 test cases for each API, then you found you need to create 50x20 = 1000 HTTP Requests. Then you have trouble to find one of the test case within the 1000 test cases. And the develop team come and tell you that they add a new field called 'AuthToken' within the "params" field... And then you spend over 1 week hard work to change all the 1000 test cases to include the 'AuthToken' field. After that, they come to tell you that actually you need to test both cases that with/without the 'AuthToken'... lol... 


Besides extract the variables from the JMeter test script and put them into a csv file, it is good to extract the Json request to a CSV file for seperate mangement as well. In order to do that, we can to use Json Templates to read data from csv files into the Jmeter scripts. We can put multiple test cases into one csv file, so that we can have less csv files to manage the test cases. In next two sections, we will talk about how to setup Json Templates and use CSV Data Set Config to do data abstraction and use While Controllers to read data from the CSV file.