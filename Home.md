BlazeMeter API client provide you capabilities for working with BlazeMeter API from your Java application.

Just add the following dependency to your pom.xml file:

```
<dependency>
    <groupId>com.blazemeter</groupId>
    <artifactId>blazemeter-api-client</artifactId>
    <version>1.3</version>
</dependency>
```

For easier development we wrapped a lot of additional options in one simple class: [BlazeMeterUtils.java](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/utils/BlazeMeterUtils.java). See short instructions [how you can use it](BlazeMeterUtils-guide).

If you use proxy server see instructions [how to set up proxy](Proxy-Configuration).

Now a short list of features of this library:

* [**User**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/User.java)
   - Get list of user Accounts;

* [**Account**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/Account.java)
   - Create Workspace;
   - Get list of Workspaces;

* [**Workspace**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/Workspace.java)
   - Get Workspace;
   - Create Project;
   - Get list of Projects;
   - Get list of Single Tests;
   - Get list of Multi Tests;

* [**Project**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/Project.java)
   - Create Single Test;
   - Get list of Single Tests;
   - Get list of Multi Tests;

* [**Single Test**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/test/SingleTest.java)
   - Start;
   - Start external;
   - Start with properties;
   - Get Single test;

* [**Multi Test**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/test/MultiTest.java)
  - Start;
  - Get Multi test;

* [**Anonymous Test**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/test/AnonymousTest.java)
   - Start external;

* [**Test Detector**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/test/TestDetector.java)
   - Detect Test;

* [**Session**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/Session.java)
   - Post properties;
   - Download JTL report;
   - Terminate external;

* [**Master**](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/Master.java)
   - Get public report link;
   - Download JUnit report;
   - Get list of Sessions;
   - Stop;
   - Terminate;
   - Get Master status;
   - Get summary report;
   - Get functional report;
   - Post notes;
   - Post properties;
   - Get CI status;



