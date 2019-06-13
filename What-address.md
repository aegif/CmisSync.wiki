When you add a new folder, CmisSync asks you for an address.  
What is this address, and where can you find it?

If you can access your documents via the Internet, then:

1. Go to the web page where your documents are shown,
2. Copy the content of your browser's address bar,
3. Paste it as the address,
4. CmisSync will use this address to guess what your server is.
5. If CmisSync fails guessing, please ask your administrator or IT support: "What is the CMIS URL for the ECM server?"

Here are the CMIS addresses for a few CMIS servers (just replace <host> with the server name or IP address and port if necessary):

* Alfresco 4.2 and later: `http://<host>/alfresco/api/-default-/public/cmis/versions/1.1/atom`
* Alfresco 4.0 and 4.1: `http://<host>/alfresco/cmisatom`
* Alfresco 3.4: `http://<host>/alfresco/service/cmis`
* Cincom ECM 2.1: `http://<host>:7070/cmis-connector/atom/cincom-ecm`
* EMC Documentum: `http://<host>/cmis/resources/`
* EMC Documentum: `http://<host>/emc-cmis/resources/`
* EMC Documentum with emc-cmis-ea.war: `http://<host>/emc-cmis-ea/resources/`
* EMC Documentum: `http://<host>/emc-cmis-weblogic/resources/`
* EMC Documentum: `http://<host>/emc-cmis-wls/resources/`
* EMC Documentum: `http://<host>/emc-cmis-was61/resources/`
* EMC Documentum: `http://<host>/emc-cmis-wls1030/resources/`
* eXo Platform: `http://<host>/portal/rest/cmisatom`
* IBM Connections: `https://<host>/files/basic/cmis/my/servicedoc`
* IBM FileNet: `http://<host>/p8cmis/resources/Service`
* [LogicalDOC](http://www.logicaldoc.com): `http://<host>/logicaldoc/service/cmis`
* Magnolia: `http://<host>/<contextPath>/.magnolia/cmisatom/`
* Microsoft SharePoint 2010: `http://<host>/_vti_bin/ListData.svc` (CMIS not available on Foundation)
* Microsoft SharePoint 2013: `http://<host>/_vti_bin/cmis/rest?getRepositories` (CMIS not available on Foundation)
* Microsoft SharePoint 2013 subsite: `http://<host>/<subsite>/_vti_bin/cmis/rest?getRepositories` (must [activate CMIS](http://sharepoint.stackexchange.com/questions/59189/how-to-activate-and-use-cmis-for-a-sharepoint-2013-server) individually for EACH site and subsite)
* NemakiWare: `http://<host>/core/atom/bedroom`
* Nuxeo: `http://<host>/nuxeo/atom/cmis`
* OpenCMIS FileShare: `http://<host>/fileshare/atom`
* [OpenKM](https://www.openkm.com/): `http://<host>/OpenKM/cmis/atom`
* SAP NetWeaver Cloud Document Service: `http://<host>/<context>/atom`
* xCMIS: `http://<host>/xcmis/rest/cmisatom`
* (please add if you know more)

Not on-premise:

* Lotus Live: `https://apps.lotuslive.com/files/basic/cmis/my/servicedoc` (official gateway)
* OpenText ELS 10.2.0: `http://ec2-184-72-233-127.compute-1.amazonaws.com/ot-cmisatom/atom` (third-party gateway)
* (please add if you know more)