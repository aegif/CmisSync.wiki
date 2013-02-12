When you add a new folder, CmisSync asks you for an address.  
What is this address, and where can you find it?

If you can access your documents via the Internet, then:

1. Go to the web page where your documents are shown,
2. Copy the content of your browser's address bar,
3. Paste it as the address,
4. CmisSync will use this address to guess what your server is.
5. If CmisSync fails guessing, then you will have to ask your administrator: "What is the CMIS URL for the ECM server?"

Here are the CMIS addresses for a few CMIS servers (just change the server name or IP address):

* Alfresco 4.0+: `http://servername/alfresco/cmisatom`
* Alfresco 3.4: `http://servername/alfresco/service/cmis`
* EMC Documentum: `http://servername/cmis/resources/`
* EMC Documentum with emc-cmis-ea.war: `http://servername/emc-cmis-ea/resources/`
* eXo Platform: `http://servername/xcmis/rest/cmisatom`
* IBM Connections: `https://servername/files/basic/cmis/my/servicedoc`
* IBM FileNet: `http://servername/p8cmis/resources/Service`
* Magnolia: `http://servername/<contextPath>/.magnolia/cmisatom/`
* Microsoft SharePoint 2010: `http://servername/_vti_bin/ListData.svc` (CMIS not available on Foundation)
* Microsoft SharePoint 2013: `http://servername/cmis/rest/` (CMIS not available on Foundation)
* NemakiWare: `http://servername/Nemaki/atom`
* Nuxeo: `http://servername/nuxeo/atom/cmis`
* OpenCMIS FileShare: `http://servername/fileshare/atom`
* SAP NetWeaver Cloud Document Service: `http://servername/<context>/atom`
* xCMIS: `http://servername/xcmis/rest/cmisatom`
* (please add if you know more)

Not on-premise:

* Google Drive: `https://cmis.cloudoku.com/atom` (third-party gateway)
* Lotus Live: `https://apps.lotuslive.com/files/basic/cmis/my/servicedoc` (official gateway)
* OpenText ELS 10.2.0: `http://ec2-184-72-233-127.compute-1.amazonaws.com/ot-cmisatom/atom` (third-party gateway)
* (please add if you know more)