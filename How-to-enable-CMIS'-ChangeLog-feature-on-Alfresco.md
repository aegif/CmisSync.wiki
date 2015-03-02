1) Add the following lines at the end of `tomcat/shared/classes/alfresco-global.properties`

```
### Enable CMIS Change Log for CmisSync ###
audit.enabled=true
audit.alfresco-access.enabled=true
audit.cmischangelog.enabled=true
```

2) Restart Alfresco.

3) In Alfresco, create a folder and remove it. Anywhere is fine. Due to a bug in Alfresco, you have to perform a change (any change is OK) before ChangeLog starts working correctly.

4) You can now use CmisSync to synchronize documents efficiently.

---

For more information, see http://wiki.alfresco.com/wiki/CMIS#Enabling_the_Change_Log