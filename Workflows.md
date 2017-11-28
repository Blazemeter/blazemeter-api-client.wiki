### Get list of test
   This flow you can see in [TestsListFlow.java](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/ciworkflow/TestsListFlow.java#L30). This method return list of test from all your account and workspaces. It's used the following algorithm:
   1. Get all accounts;
   2. For each account get workspaces;
   3. For each workspace get all tests;
   4. For each workspace get all multi-tests.