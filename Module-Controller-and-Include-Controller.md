This page introduces how to use Module Controller and Include Controller to reuse the test plan fragments.
Module Controller

Here, we create another thread group for this.

To use the Module Controller, right click the parent node -> 'Add' -> 'Logic Controller' -> 'Module Controller'.

In the Module Controller, from the same Thread Group, create another Module Controller, and in the Module Controller, select 'Test Plan> ...>Demo.

Add a View Result Tree within the thread group.

Run the test.


And it works.


 Include Controller

The include controller is designed to use an external jmx file. 

To use it, create a Test Fragment underneath the Test Plan and add any desired samplers, controllers etc. below it. Then save the Test Plan. The file is now ready to be included as part of other Test Plans.

The Include Controller can be found under: 'Add' ->  'Logic Controller' -> 'Include Controller'.


What's Next?

Now we should have a pretty good JMeter API test framework ready for use. The next section, we will talk about how to use this API test framework, adding test cases, how to expand the JMeter script to do performance test.