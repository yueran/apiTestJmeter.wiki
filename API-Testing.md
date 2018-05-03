This page gives an overview of API Testing

API Testing Page navigation


Brief introduction about API Testing Tools

The Apache JMeterTM desktop application is an open source software, a 100% pure Java application which can designed to load test functional behavior and measure performance. The type of test that Apache JMeter can do include:

    Web - HTTP, HTTPS
    SOAP
    FTP
    Database via JDBC
    LDAP
    Message-oriented middleware (MOM) via JMS
    Mail - SMTP(S), POP3(S) and IMAP(S)
    MongoDB (NoSQL)
    Native commands or shell scripts
    TCP


Here we use the Apache JMeter for RESTful API test.

To learn more about the Apache JMeter, please visit http://jmeter.apache.org/
 The test design principles

The main principle for designing the test when I built the JMeter API testing framework is to extract the test data apart from the test scripts to acheive data-driven test.

The benefits and also the reasons that I did in this way are:

     Better test case management. 

 By extracting data to a csv file, it gives the tester the flexibility to create folders, csv files to manage the test cases. He/she can easily create/change the structure of the test cases like set different levels of the test. And put test cases for one API into one csv file.

    Easy to use and mantain the test plan.

Since the test cases are plain csv file. The testers can easily add test cases themselves without knowing any specific scripting language if the test case type is present. If we need another level of test containing new testing logic, then a tester with JMeter scripting knowledge might needed to add another logic controller node into the test plan.

    Easy expanding the test cases.

 Adding a test case is as simple as adding one line in the test data csv file.

    More Accurate analysis

JMeter has tons of listeners you can use to analysis the results like the average/Min/Max response time for each http request.

    Better test case recovery

 As long as you save your test data in a safe place, it would not be end of the world if you accidently delete the JMeter test plan and try to recover it. (Note, even I say this, please don't delete the original JMeter test plan for this demo or the Cinema CMS. It will still take some time to re-build the logic inside the JMeter script. Make a copy and play with it if you like)

    Performance Test

In JMeter, you can expand the JMeter script to do performance test by increasing the Number of Threads(users) and Loop Count.

If you are interested of how the test framework looks. API Testing Framework Design section will show you how I build the test framework step by step.