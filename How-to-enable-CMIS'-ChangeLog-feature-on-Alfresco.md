1) Add the following lines at the end of `tomcat/shared/classes/alfresco-global.properties`

```
# Enable CMIS Change Log
audit.enabled=true
audit.alfresco-access.enabled=true
audit.cmischangelog.enabled=true
```

2) Restart Alfresco.

---

For more information, see http://wiki.alfresco.com/wiki/CMIS#Enabling_the_Change_Log