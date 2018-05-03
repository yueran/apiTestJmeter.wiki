This page introduces how to use listeners and assertions to analysis the results.
Listeners

Listeners can not only 'listening' to the results, but also can help you to view the response data, and save it for future use.

The listeners that we use in our demo are:

View Results Tree - Shows a tree of all sampler responses. You can use it to view the response for any sample. (Please note that, view results tree cannot be used for the load testing, since it consumes lots of resources)

Aggregate Report - Shows the response information for each http request. min,max, average, error rate, approximate throughput(request/second) and Kilobytes per second throughput.

Save response to a file - It will create a file of the response data.

Assertion Results - It reports the failures of any Assertions. (Please do not use it during load test)

For the details of the usage of the listeners, please visit: The Listeners section in JMeter website.
Auto Error checking and Assertions

 To verify whether the test is 'fail' or 'pass', you need to check the json response data. To do manual check, the View Results Tree', 'Aggregate Report', and 'Save response to a file' are very good tools to check the json response results. While you can also do automatic check by using the Assertions in JMeter.

There are various assertions you can use: Response Assertions, Regula Expression Extractor, BeanShell or UBIK-LOAD-PACK. Please note that all assertions come with a cost. Most of them will eat your CPU or memory. So be cacious when using them. There is a good article for How to Use JMeter Assertions in 3 Easy Steps.

Here I will give a simple example of how to use response assertions to do automatic check. 


Response Assertions

From your HTTP Request that you want to do the Assertion: 

'Add' -> 'Assertion' -> 'Response Assertion'

Here we can do two type of assertions:

Assertion on the response Code: Select 'Response Code' under 'Response Field to Test'. This is to check whether the response has HTTP errors. 

Assertion on the TextResponse: Select 'Text Response' under 'Response Field to Test'. This is to check the response data errors.


Verify the result

Now let's disable the api_auth, and make sure on the Cinema CMS, the API Methods Setting for the test APIs are 'Auth Required'. Then Run the test.

 Assertion Results:


View Results Tree:


Now it detects the errors automatically.

For more complex assertions, you may need to use Beanshell, or BSF Assertions etc.


Response assertion for each line in CSV file.

As in our API testing case, we have CSV file containing multiple test cases. It is essential to find a way to check the result for each line of request in the CSV file. To do this, we need a function called: __StringFromFile.(http://jmeter.apache.org/usermanual/...StringFromFile)

To apply this function:

1. create a error checking policy file containing the expected result string in that policy file according to each test case.

2. Under the HTTP Request, create a Response Assertion listener with the pattern

${__StringFromFile(${policyFileDir)}

Apply to: 'Main sample and sub-samples'

Response Field to Test: 'Text Response'

Pattern Matching Rules: 'Contains'

3. Save the settings, and run the test.


What's next?

As the test plan goes complex, it will be great if we can re-use some of the test plan fragments. So that when variables changed at one place, we do not need to search/change it everywhere, instead, we just need to change at one place, and the rest part of the test plan will change itself. In next section, we will talk about how to use  Module Controller and Include Controller for substituting test plan fragments into the current test plan.