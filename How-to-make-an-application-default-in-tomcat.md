Delete everything under the ROOT directory, and move everything that was previously under the (CATALINA_BASE)/webapps/mywebapp/ directory, toward this (CATALINA_BASE)/webapps/ROOT directory. 
In other words, what was previously 
.../mywebapp/WEB-INF should now be 
.../ROOT/WEB-INF (and not .../ROOT/mywebapp/WEB-INF).

Just by doing this, you have already made your webapp into the Tomcat default webapp.
Restart Tomcat and you're done.

Addendum 1 - If you are deploying your application as a war file
==================================================================
The above instructions relate to the situation where you are "manually" deploying your application as a directory-and-files structure under the /webapps directory. 
If instead you are using the "war" method to deploy your application, the principle is about the same :
- delete the ROOT directory
- name your war file "ROOT.war" (capitals mandatory)
- drop the ROOT.war file directly in the /webapps directory.
Tomcat will automatically deploy it.

Addendum 2 - If for some reason we want in another way
===========================================================
If, for some reason, you do not want to deploy your application under the CATALINA_BASE/webapps/ROOT subdirectory, or you do not want to name your war-file "ROOT.war".

Method 2.1
- Place your war file outside of CATALINA_BASE/webapps (it must be outside to prevent double deployment).
- Place a context file named ROOT.xml in CATALINA_BASE/conf/<engine name>/<host name>. 
The single <Context> element in this context file MUST have a docBase attribute pointing to the location of your war file. The path element should not be set - it is derived from the name of the .xml file.

Method 2.2
If you really know what you are doing..
- leave your war file in CATALINA_BASE/webapps, under its original name
- turn off autoDeploy and deployOnStartup in your Host element in the server.xml file.
- explicitly define all application Contexts in server.xml 
< Context path=”" debug=”0″ docBase=”myapp” > inside the <Host> element in server.xml.
You must do this, because you have disabled all the Tomcat auto-deploy mechanisms, and Tomcat will not deploy your applications anymore unless it finds their Context in the server.xml.

Note that this last method also implies that in order to make any change to any application, you will have to stop and restart Tomcat.


Method 2.3 - To set the default main page of a web application.
=========================================================================
Inside $TOMCAT_HOME/conf/web.xml there is a section called <welcome-file-list>
The default servlet attempts to load the index.* files in the order listed.
Can specify the desired page name as the default web application main page.
By doing this can set the default main page of the web application.

