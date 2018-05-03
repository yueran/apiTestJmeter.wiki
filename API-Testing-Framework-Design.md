This page introduces the current most effective techniques and methods to setup RESTful API Testing Framework with JMeter

JMeter is a powerful testing tool while if you do not know how to use it effeciently, it will be very chanllenging to mange and maintain the JMeter scripts. In this section, I will show you the basic idea of how JMeter works and how to setup a basic JMeter test plan. Also, I will show you how to build a nice automation API test framework and how to parameterize your JMeter test cases and transform your JMeter API test framework into a data-driven test framework. If you already know JMeter and is a JMeter expert, you can still read through this for fun and  contribute to make a better and nicer testing framework.


What you will be expecting to know from this section

    Get a general idea of JMeter 
    How to setup a simple test plan with JMeter 
    How to setup and import global variables from a CSV file 
    How to setup and use Json Templates to simplify the test suites 
    How to use CSV Data Set Config to do data abstraction and use While Controllers to read data from the CSV file 
    How to set HTTP Cookie with HTTP Cookie Manager for Authentication 
    How to use Bean Shell to write script parsing parameters 
    How to setup JDBC Connection with database from JMeter 
    How to analysis test results  
    How to use Module Controller and Include Controller to modularize reusable fragments 
    How to expand the JMeter script to do performance test 


OK, before you getting really confused about all those 'How-tos', let's start with a simple example to get a little feeling about it.


If you want to have a general idea of how JMeter works, it is good to read the tutorial at http://jmeter.apache.org/before process to the next section.