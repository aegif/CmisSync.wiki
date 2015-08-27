Welcome to the [CmisSync](http://cmissync.com) wiki, feel free to edit mistakes, add you own tips, etc!

---
User:
* [[How to install CmisSync]] ([[ja|インストール方法]])
* [[How to install CmisSync on Mac OS X]]
* [[How to install CmisSync on Linux]]
* [Syncing a folder](http://youtu.be/668N8X7k4c4) (video tutorial)
* [[What address]] ([[ja|CMISサーバーのアドレス]])
* [[Remove a synchronized folder]] ([[ja|フォルダを同期対象から除外する]])
* [[How CmisSync handles conflicts]] ([[ja|コンフリクト(競合)発生時の処理]] [[fr|Comment CmisSync gère les conflits]])
* [[Reset settings]]
* [[Uninstalling]] ([[ja|アンインストール]])
* [[Command-Line CmisSync on Mac]]

Administrator:
* [[Improving performance]]
* [[Making each change a new version]]
* [[How to enable CMIS' ChangeLog feature on Alfresco]]
* [[Using CmisSync with IBM FileNet Content Engine]]

Developer:
* [[Contributors Agreement]]
* [[Getting started with CmisSync development]]
* [[Unit tests]]
* [[Internals]]
* [[Packaging]]

News: [Forum](http://groups.google.com/group/cmissync), [Twitter](https://twitter.com/CmisSync1), [Google Plus](https://plus.google.com/u/0/102274850626599108196), [Facebook](https://www.facebook.com/CmisSync)

---

# Currently supported:

CMIS servers:
<table>
<tr><th>CMIS server</th><th>Support</th><th>Online test server available to us</th></tr>
<tr><td><a href="http://alfresco.com">Alfresco</a> 4.2+</td><td><font color="green">SUPPORTED</font></td><td>YES (Enterprise 4.2)</td></tr>
<tr><td><a href="http://ecm.cincom.com/">Cincom ECM</a></td><td><font color="green">SUPPORTED</font></td><td>YES</td></tr>
<tr><td><a href="http://www.emc.com/domains/documentum">EMC Documentum</a></td><td><font color="green">SUPPORTED</font></td><td>NO, please help by giving <a href="mailto:CmisSync@aegif.jp">us</a> a URL/user/password to your test server!</td></tr>
<tr><td><a href="http://www.graudata.com/english/DataSpace">GRAU Data Space</a></td><td><font color="green">SUPPORTED</font></td><td>YES</td></tr>
<tr><td><a href="http://www.ibm.com/software/data/content-management/filenet-content-manager/">IBM FileNet</a></td><td><font color="green">SUPPORTED</font></td><td>YES (P8 Content Manager 5.1.0)</td></tr>
<tr><td><a href="http://technet.microsoft.com/en-us/evalcenter/hh973397.aspx">Microsoft SharePoint</a></td><td><font color="green">SUPPORTED</font></td><td>YES (2013 trial), please help by giving <a href="mailto:CmisSync@aegif.jp">us</a> a URL/user/password to your test server!</td></tr>
<tr><td><a href="http://NemakiWare.com">NemakiWare</a></td><td><font color="green">SUPPORTED</font></td><td>YES</td></tr>
<tr><td><a href="http://Nuxeo.com">Nuxeo</a></td><td><font color="green">SUPPORTED</font></td><td>YES (5.6 or above)</td></tr>
<tr><td><a href="http://ods.io/">OpenDataSpace</a></td><td><font color="green">SUPPORTED</font></td><td>YES</td></tr>
<tr><td><a href="http://www.ibm.com/developerworks/lotus/products/connections/">IBM Connections</a></td><td><font color="red">CRASH</font></td><td>YES - Please help by <a href="https://issues.apache.org/jira/browse/CMIS-593">solving this problem</a>!</td></tr>
<tr><td><a href="http://www.exoplatform.com/">eXo Platform</a></td><td><font color="red">CRASH</font></td><td>YES - Please help by <a href="https://issues.apache.org/jira/browse/CMIS-593">solving this problem</a>!</td></tr>
<tr><td>Any other <a href="http://en.wikipedia.org/wiki/Content_Management_Interoperability_Services">CMIS</a> server?</td><td></td><td>Please help by giving <a href="mailto:CmisSync@aegif.jp">us</a> a URL/user/password to your test server!</td></tr>
</table>

Client OS:
<table>
<tr><th>OS</th><th>Support</th><th>Notes</th></tr>
<tr><td>Windows 8 64bit</td><td><font color="green">SUPPORTED</font></td><td>Reboot needed</td></tr>
<tr><td>Windows 8 32bit</td><td><font color="green">SUPPORTED</font></td><td>Reboot needed</td></tr>
<tr><td>Windows 7 64bit</td><td><font color="green">SUPPORTED</font></td><td></td></tr>
<tr><td>Windows 7 32bit</td><td><font color="green">SUPPORTED</font></td><td></td></tr>
<tr><td>Windows Vista SP2 or above</td><td><font color="green">SUPPORTED</font></td><td></td></tr>
<tr><td>Windows Vista SP1 or below</td><td><font color="red">NOT SUPPORTED</font></td><td>Would need to port CmisSync to a lower .NET</td></tr>
<tr><td>Windows XP</td><td><font color="red">NOT SUPPORTED</font></td><td>See <a href="https://github.com/nicolas-raoul/CmisSync/issues/29">issue 29</a></td></tr>
<tr><td>Linux openSUSE</td><td><font color="orange">SOME BUGS</font></td><td></td></tr>
<tr><td>Linux Ubuntu</td><td><font color="orange">SOME BUGS</font></td><td>Need to <a href="http://www.integratedwebsystems.com/2013/04/install-mono-3-0/">upgrade to Mono 3.x</a></td></tr>
<tr><td>Mac</td><td><font color="red">NOT FINISHED</font></td><td>Anyone interested in porting?</td></tr>
<tr><td>Android</td><td><font color="red">NOT SUPPORTED YET</font></td><td>Anyone interested in <a href="https://github.com/nicolas-raoul/CmisSync/issues/30">porting</a>?</td></tr>
<tr><td>iOS</td><td><font color="red">NOT SUPPORTED YET</font></td><td>Anyone interested in <a href="https://github.com/nicolas-raoul/CmisSync/issues/64">porting</a>?</td></tr>
</table>

Security:
<table>
<tr><th>Environment</th><th>Support</th><th>Testers</th></tr>
<tr><td>Basic HTTP</td><td><font color="green">SUPPORTED</font></td><td>Nicolas Raoul</td></tr>
<tr><td>SSL</td><td><font color="green">SUPPORTED</font></td><td>Nicolas Raoul</td></tr>
</table>