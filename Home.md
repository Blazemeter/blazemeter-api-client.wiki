BlazeMeter API client provide you capabilities for working with BlazeMeter API from your Java application.

Just add the following dependency to your pom.xml file:

```
<dependency>
    <groupId>x</groupId>
    <artifactId>x</artifactId>
    <version>x</version>
</dependency>
```

For easier development we wrapped a lot of additional options in one simple class: [BlazeMeterUtils.java](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/utils/BlazeMeterUtils.java). See short instructions [how you can use it](BlazeMeterUtils-guide).

If you use proxy server see instructions [how to set up proxy](Proxy-Configuration).

Now a short list of features of this library:

* [<h4>User</h4>](https://github.com/Blazemeter/blazemeter-api-client/blob/master/src/main/java/com/blazemeter/api/explorer/User.java)

   - Get list of user Accounts;

* <h4>Account</h4>

   - Create Workspace;

   - Get list of Workspaces;

* <h4>Workspace</h4>

   - Create Project;

   - Get list of Projects;

   - Get list of Single Tests;

   - Get list of Multi Tests;

* <h4>Project</h4>

   - Create Single Test;

   - Get list of Single Tests;

   - Get list of Multi Tests;

* <h4>Single Test</h4>

   - Start;

   - Start external;

* <h4>Multi Test</h4>

  - Start;

* <h4>Anonymous Test</h4>

   - Start external;

* <h4>Session</h4>

   - Send data;

   - Post properties;

   - Download JTL report;

   - Terminate external;

* <h4>Master</h4>

   - Get public report link;

   - Download JUnit report;

   - Get list of Sessions;

   - Stop;

   - Terminate;

   - Get Master status;

   - Get summary report;

   - Get functional report;

   - Post notes;

   - Get CI status;



