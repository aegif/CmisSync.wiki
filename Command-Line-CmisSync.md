CmisSync can be run without the graphical user interface.

Usage: `CmisSync.Console.exe`

It runs only one synchronization cycle. To synchronize every 5 minutes for instance, please call `CmisSync.Console.exe` from a scheduling software like [cron](https://en.wikipedia.org/wiki/Cron) on Linux/Mac and [Scheduled Tasks](http://windows.microsoft.com/en-US/windows/schedule-task#1TC=windows-7) on Windows.

You can also choose a particular synchronized folder(s):
```
CmisSync.Console.exe MyFolder
CmisSync.Console.exe MyFolder1 MyFolder2
```
The identifiers can be found in your config.xml file.

To configure new synchronized folders, you can either:

- Start the normal CmisSync GUI and use the Add Synchronized Folder wizard
- Use the wizard on another computer and copy the XML file (you will need to edit the password)
- Write the XML `C:\Users\theuser\AppData\Roaming\cmissync\config.xml` from scratch, here is a sample (replace `theuser` with your user name):

```
<?xml version="1.0" encoding="utf-8"?>
<CmisSync xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <configSchemaVersion>1</configSchemaVersion>
  <notifications>true</notifications>
  <singleRepository>false</singleRepository>
  <frozenConfiguration>false</frozenConfiguration>
  <log4net>
    <appender name="CmisSyncFileAppender" type="log4net.Appender.RollingFileAppender">
      <file value="C:\Users\theuser\AppData\Roaming\cmissync\debug_log.txt" />
      <appendToFile value="true" />
      <rollingStyle value="Size" />
      <maxSizeRollBackups value="5" />
      <maximumFileSize value="1MB" />
      <staticLogFileName value="true" />
      <layout type="log4net.Layout.PatternLayout">
        <conversionPattern value="%date [%thread] %-5level %logger [%property{NDC}] - %message%newline" />
      </layout>
    </appender>
    <root>
      <level value="DEBUG" />
      <appender-ref ref="CmisSyncFileAppender" />
    </root>
  </log4net>
  <folders>
    <folder>
      <name>projectA</name>
      <path>C:\Users\theuser\CmisSync\projectA</path>
      <url>http://server:8080/alfresco/api/-default-/public/cmis/versions/1.1/atom</url>
      <repository>-default-</repository>
      <remoteFolder>/Sites/projectA/documentLibrary</remoteFolder>
      <user>user1</user>
      <password>thepassword</password>
      <issuspended>false</issuspended>
      <syncatstartup>true</syncatstartup>
      <pollinterval>5000</pollinterval>
    </folder>
    <folder>
      <name>projectB</name>
      <path>C:\Users\theuser\CmisSync\projectB</path>
      <url>http://server:8080/alfresco/api/-default-/public/cmis/versions/1.1/atom</url>
      <repository>-default-</repository>
      <remoteFolder>/Sites/projectB/documentLibrary</remoteFolder>
      <user>admin</user>
      <password>thepassword</password>
      <issuspended>false</issuspended>
      <syncatstartup>true</syncatstartup>
      <pollinterval>5000</pollinterval>
    </folder>
  </folders>
</CmisSync>
```

For the last two methods, you must create the local folder (for instance `C:\Users\theuser\CmisSync\projectA`) of each `<folder>` block manually before starting for the first time.