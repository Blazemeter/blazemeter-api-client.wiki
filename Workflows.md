### Start Test
   This flow you can see in [CiBuild.java](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/ciworkflow/CiBuild.java#L40). This Class takes the following parameters: 
   * `test` - the test, that will be start on the BlazeMeter;
   * `properties` - properties, that will be send to the `test`. Properties must be a comma-separated string of `key=value` pairs, for example: `username=USER_ADMIN,password=ADMIN_PASS`;
   * `notes` -  notes, that will be add to report;
   * `isDownloadJtl` - select this option for download JTL report;
   * `isDownloadJUnit` - select this option for download JUnit report;
   * `junitPath` - path in which will be saved JUnit report;
   * `jtlPath` - path in which will be saved JUnit report;
   * `workspaceDir` - parent path to `junitPath` and `jtlPath`.

### Get list of test
   This flow you can see in [TestsListFlow.java](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/ciworkflow/TestsListFlow.java#L30). This method return list of test from all your account and workspaces. It's used the following algorithm:
   1. Get all accounts;
   2. For each account get workspaces;
   3. For each workspace get all tests;
   4. For each workspace get all multi-tests.
