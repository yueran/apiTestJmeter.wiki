This page shows how to use CSV Data Set Config to do data abstraction and use While Controllers to read data from the CSV file.
Testing Prerequisites  

 Have the test plan ready from 'Setup Json Template'

 Setup CSV Data Set Config

1. Create a Once Only Controller

As we have more elements within the test plan, we can use Logic Controller to organize elements/test cases into a group and let our test plan have a better structure to manage with.

Here we create a Once Only Controller by: 

Right click the thread group -> Select 'Add' -> Logic Controller -> Once Only Controller

And we can name the Once Only Controller to 'Demo'

Drag The HTTP Request and View Results Tree into that once only controller


2. Parametrize json templates

You may can still recall that in the previous section that, we have put the following lines in the json template file:

 {

"id": "ingest-list",

"method": "ingest-list",

"params": { },

"jsonrpc": "2.0",

}

Here let's take a look at json request samples for other APIs:

{

   "id": "transmission-list",

   "method": "transmission-list",

   "params": {

       "maxResults": "5",

       "orderbyKey": ["status"],

       "orderbyOrder": ["ASC"],

   },

   "jsonrpc": "2.0"

}

{

    "id": "command-list",

    "method": "command-list",

    "params": {

        "max_results": "5",

        "orderby_key": ["status"],

        "orderby_order": ["ASC"],

      

    },

    "jsonrpc": "2.0"

}

{

    "id": "transmission-submit",

    "method": "transmission-submit",

    "params": {

        "notes": "",

        "addressingMode": "ALL",

        "schedulingMode": "IMMEDIATE",

        "FECLevel": "",

        "runAt": "",

        "name": "",

        "queueId": "B827ED46-5864-493D-957D-6A83CE20E000",

        "modeId": "2496F26C-03F0-475B-A977-AD888E2E59EE",

        "autoPublish": "false",

        "siteIds":["777997"],

        "siteGroupIds":[""],

        "packageIds":["178246a0-5acd-4c39-8f48-576f3e2f50af"],

        "AuthToken":"09ff4e35b74a313c206e300341077498"

    },

    "jsonrpc": "2.0"

}

{

    "id": "transmission-status",

    "method": "transmission-status",

    "params":{"transmissionId":"255e8839-0c24-4fff-9bd9-e4882d85918c",


    },

    "jsonrpc":"2.0"

}
As we can see, although the params are different for different APIs, the general structure is the same:
It has an 'id', a 'method', a 'params' body and 'jsonrpc'. So that it gives us a possibility that just one general Json templates to test all the APIs.

Now, let's change the contents in the json templates from:

{

"id": "ingest-list",

"method": "ingest-list",

"params": { },

"jsonrpc": "2.0",

}

to:

{

    "id": "${__eval(${STR_ID})}",

    "method": "${__eval(${STR_METHOD})}",

    "params":{${__eval(${STR_PARAMS})}

    },

    "jsonrpc":"${__eval(${STR_JSONRPC})}"

}

And save the file.


3. Create Json request data csv file

 From your project home directory, create a folder called: testData

Create a csv file called demo_statusCheck.csv within the testData folder.

 STR_Demo_TestCase_statusCheck;STR_ID;STR_METHOD;STR_PARAMS;STR_JSONRPC;

Demo_TestCase_statusCheck;Demo_TestCase_statusCheck;ingest-list;;2.0


 4. Create CSV Data Set Config

Right click the once only controller 'demo' that we just created -> Select 'Add' -> Config Elements -> CSV Data Set Config.

Put the directory where your Json request data csv file is in the Filename. Here of course you can put ${Project_ROOT} to replace the actual project root directory. So, I put ${Project_Root}/testData/demo_statusCheck.csv in the Filename

Put a Delimiter in 'Delimiter(use '\t' for tab):  ;

Here I use ';'

 Select 'Stop thread on EOF?:' True


Create While Controller

Under the Once Only Controller that you just created in step 1, create a while controller by:

1. Right click the Thread Group -> Select 'Add' -> Logic Controller -> While Controller, and let's call it 'DemoLoop'

2. In the Condition (function or variable), type the following line:

${__jexl("${STR_Demo_TestCase_statusCheck}"!="<EOF>")}

3. Drag the 'CSV Data Set Config' and the HTTP Request into the 'DemoLoop'


Run the test

Click 'Run' to run the test... And  yeah! it works!

Now we can add multiple test cases into the Json request data CSV file, so that we can run multiple test cases at one time.

 In the demo_statusCheck.csv file put following lines:

STR_Demo_TestCase_statusCheck;STR_ID;STR_METHOD;STR_PARAMS;STR_JSONRPC;

Demo_TestCase_statusCheck_ingest-list;Demo_TestCase_statusCheck_ingest-list;ingest-list;;2.0;

Demo_TestCase_statusCheck_transmission-list;Demo_TestCase_statusCheck_transmission-list;transmission-list;;2.0;

Demo_TestCase_statusCheck_command-list;Demo_TestCase_statusCheck_command-list;command-list;;2.0;

  and run the test again.


Now we have three test cases running successfully within one HTTP request! 


What's next?

In most of the cases, the API always have authentication to ensure better security. In Cinema CMS, it uses method 'api-auth'. By calling this method, it returns a valid token string which can be used to call other methods which require authentication. A token is valid for 30 minutes with current application after the last successful use. Here I will show you how to include the authentication within our JMeter API test plan in next section.