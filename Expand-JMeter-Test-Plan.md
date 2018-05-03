This page shows how to test all the APIs with our current JMeter Test Framework.
Test Planning

The API test focuses on the evaluation of input values and returned data. Before writing your test code, you may need to spend some time to think about what you will test and how you will be performing the test.

Depending on the complexity of the task, you may need to create a test-specification or design document and have it reviewed by your peers. This document will serve as a road map to your testing and, thus, make your tests easier to write providing better test coverage.
Test Organization
Some examples of levels of test:

Level 1- Verify no http Errors. If http status code is 200, it means the status is OK. Otherwise if the status code is 4xx, 5xx, it means it has http Errors. Here is a link shows the HTTP status codes.

Level 2 - Verify contents in Json response data. Verify no errors in Json response data. And the Json response contains correct data.

Level 3 - API Functionalities and Error Handling. Apply testing techniques such as equivalence test, boundary value analysis and error guessing and write test cases for the API

Level 4 -  API workflow test. Test the API functionalities based on the specification you have. And test the API workflow.

 For Level 1 and 2, I have one csv file containing all API tests. And use Assertion to detect HTTP Errors and Errors in Json response data. Also I saved the response to csv file for further manual check. ( All the manual check can be gradually automated )

For Level 3, I have one csv file for each test API, containing all the API functionalities and error handling cases for that API. So that it would be easier to mange the test cases for each API.

For Level 4, it contains test cases follow each path of the workflow, for example, ingest-submit -> ingest-delete, ingest-submit->transmission-submit -> command-submit. This will test problems like timing problems, loss of transactions and duplication of transactions in this Level.


 Expand JMeter Scripts

When our test cases covers most of the REST functions, it would be easy to expand it to test its performance by increasing the number of request sent to each server.

To do that,  in the 'Tread Group', increase the Number of Threads(users) and Loop Count. While please be cautious that it is not recommend to add large number of request for API test.


 Conclusions

So I will end Jmeter API test framework section and hope you enjoy building the API test framework as fun as I do. I attached the APITestDemo10.zip within this page, which include the Level 1 and Level 2 test cases for Cinema CMS API test that you can play with. I left the Host ip blank. Please contact Yueran to get the test server IP if you don't have one and add it into the conf.csv file before you run the test.

The APITestDemo10.zip can also be used as a general API test framework for other projects. To use it, you can simply change the server host, port number etc in the conf.csv file and replace the test cases in the test data.


What's good for this Test Plan?

If you have read each section and played with each demo one by one, you may notice that during the test framework desgin process, I tried to extract the variables and test data apart from the JMeter script. We have a conf.csv file to contain all the global variables. We have a universal Json request template for all the APIs and manage the test data and test cases in csv files. Here are some benefits doing that:

     Better test case management. 

 By extracting data to a csv file, it gives the tester the flexibility to create folders, csv files to manage the test cases. He/she can easily create/change the structure of the test cases like set different levels of the test. And put test cases for one API into one csv file.

    Easy to use and mantain the test plan.

Since the test cases are plain csv file. The testers can easily add test cases themselves without knowing any specific scripting language if the test case type is present. If we need another level of test containing new testing logic, then a tester with JMeter scripting knowledge might needed to add another logic controller node into the test plan.

    Easy expanding the test cases.

 Adding a test case is as simple as adding one line in the test data csv file.

    More Accurate analysis

JMeter has tons of listeners you can use to analysis the results like the average/Min/Max response time for each http request.

    Better test case recovery

 As long as you save your test data in a safe place, it would not be end of the world if you accidently delete the JMeter test plan and try to recover it. (Note, even I say this, please don't delete the original JMeter test plan for this demo or the Cinema CMS. It will still take some time to re-build the logic in the JMeter script. Make a copy and play with it if you like)

    Performance Test

In JMeter, you can expand the JMeter script to do performance test by increasing the Number of Threads(users) and Loop Count.
What's Next?

For the test techiques that are used in designing the test Plan, I will add a QA theory section later with related resources and books. 

JMeter can be working with Jenkins to build continuous intergration testing servers, which we will discuss later.

I will include the Cinema CMS API framework and test suites in another section. 