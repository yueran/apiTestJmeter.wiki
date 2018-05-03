This page shows you how to include API authentication into your API test plan.


API Authentication Introduction

In most of the cases, the API always have authentication to ensure better security. 

In Cinema CMS, we have method: api-auth to do the authentication.

Method: api-auth

Return a valid token string which can be used to call other methods which require authentication. A token is valid for 30 minutes after the last successful use. Username and password are the same as the one used to login to the DCP CMS site.

Parameters:

    username(string): The file path for the ingest. (in JSON format)

Required: True

    password(string): The name of the ingest. (in JSON format)

Required: True

Return Value: (string) valid token


To enable API Authentication:

From your test Cinema CMS, browse to CMS Admin -> API and enable Json RPC 2.0 API


API Authentication Setup

An example of api-auth json request would be:

{

    "id": "auth_key",

    "method": "api-auth",

    "params":{

        "username":

            "Administrator",           

"password":

            "admin"

    },

    "jsonrpc":"2.0"

}

As we can see, it has the same json request format as our json request template. So, we can directly use our json request template to setup the api authentication.


1. HTTP Cookie Manager

Right click the Thread Group -> Select 'Add' -> Config Element -> HTTP Cookie Manager

And save your test plan with default settings.

Please note that if there is more than one Cookie Manager in the scope of a Sampler, there is currently no way to specify which one is to be used. Also, a cookie stored in one cookie manager is not available to any other manager. Which means that it is good to just use one HTTP Cookie Manger within the test plan. Use multiple Cookie Managers might causing problem.


2. Setup api_auth request

2.1 Create api_auth template

In the template folder, create another template called: api_auth_Request.json with the followoing lines:

{

"id": "auth_key",

"method": "api-auth",

"params": {

${username}:${username_Value},

${password}:${password_Value}

},

"jsonrpc": ${jsonrpc_Value}

}

Note that all the ${Variables} are saved in the conf.csv file.
2.2 Create Module for api_auth

1. For now, just copy the DemoLoop and paste it under the api_auth thread group and rename it to api_auth

2. Change the Filename in CSV Data Set Config to include the correct directory for api_auth.csv

3. In the While Controller: Condition change to ${__jexl("${STR_Demo_api_auth}"!="<EOF>")}

 Move all the Config Elements from thread group to the root directory of Test Plan so that all the thread group can use. 


3. Re-structure the json template
3.1 Update the json template

Now we have a new section for the api authentication, so we need to change the json template to include the new authentication section.

For the API Json request with Authentication, within the "params" field, it added a section:

${AuthToken}:${auth_key}

So the Json request template would be adding another section for PARAMS_AUTH, and the updated Json request template would be look like:

{

    "id": "${__eval(${STR_ID})}",

    "method": "${__eval(${STR_METHOD})}",

    "params":{${__eval(${STR_PARAMS})}

${__eval(${STR_PARAMS_AUTH})}

    },

    "jsonrpc":"${__eval(${STR_JSONRPC})}"

}
3.2 Update the data csv file

Add 'STR_PARAMS_AUTH' between the 'STR_PARAMS' and the 'STR_JSONRPC'

For now, add ;; between the value for the STR_PARAMS and STR_JSONRPC


4. Setup api-auth json request data

Always keep in mind that extract the test data from the test request script will make the test plan much more easier for maintain. So here, we can extract the username and password  value into the conf.csv file, call the json template in the Jmeter script, and call those variables for the username/password in the conf.csv file from the json request data csv file. So that no matter how many json requests we will have to call the api-auth, the only place that we need to modify when the credential changes, is simply the two lines in the conf.csv file.


4.1 Add username/password in the conf.csv

Add the following lines in your conf.csv file:

auth_token$"AuthToken"

username$"username"

username_Value$"Administrator"

password$"password"

password_Value$"admin"


 4.2 Create the api auth json request data csv file

Under your ${Project_ROOT}\testData\, create a file called api_auth.csv with following lines:

STR_Demo_api_auth;STR_ID;STR_METHOD;STR_PARAMS;STR_JSONRPC;

Demo_api_auth;Demo_api_auth;api-auth;${username}:${username_Value},${password}:${password_Value},;${jsonrpc_Value};


5. Run the test

Click the green arrow to run the test plan.


What's next?

As you can see, it returns a token which means the auth key is successfully generated. 

Now, how can we parsing the token into other api json request to make it really works? 

Next section, we will talk about how to use Bean Shell to write script parsing parameters.