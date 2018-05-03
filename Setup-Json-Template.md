This page shows how to setup Json Templates for API test.

In previous sections, we put the Json request in the Parameters Value field in the test HTTP Request. As you can see it is hard to edit and manage the test Json request when the test data mixed in the Jmeter script. One idea here is to have a universal Json templates to read the Json request data from the csv files. So that it gives a chance to the testers or anyone who are not very familiar with JMeter scripts and wants to use the JMeter API automation test framework to run the test. In this case, he/she does not need to find the places to change the Json request within the Jmeter application, instead, he/she just need to know which csv file contains the test data, and directly modify it in the csv file would be sufficient to run the test.

Testing Prerequisites 

 Have the test plan ready from 'Setup and import global variables from a CSV file'


Setup Json Templates

1. Setup Json csv file and directory

In your JMeter project folder, create a directory called 'templates'.

Create a csv file with name JsonGeneralTemplate.json in ${Project_Home}/templates/


2. Copy the data from the HTTP Request page to the Json Templates

 Copy the data from the HTTP request to the Json template json file:

 {

"id": "example-list",

"method": "example-list",

"params": { },

"jsonrpc": "2.0",

}
3. Create User Defined Variables

Right click the thread group and select 'Add' -> 'Config Element' -> 'User Defined Variables'

Click 'Add' in the 'User Defined Variables'.

Name: 'jsonTemplate'

Vaue: ${__FileToString(${Project_Home}/templates/JsonGeneralTemplate.json)}
 4. Replace the json request data with json template 

In the HTTP Request, replace the json request data with json template:

${__eval(${jsonTemplate})}


5. Run the test


 Yeah! It works!


What can be improved about this test plan?

Now we extract the data from the JMeter scripts into a csv file that we can manage the test json request in a csv file without modifying the JMeter script. 

What we need to do next? 

We can use CSV Data Set Config to do data abstraction and use While Controllers to read data from the CSV file. In this case, we can add multiple test cases for json request into one CSV file to simplify the test case management.

