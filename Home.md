Welcome to the multipleInstancesOfTomcatConfiguration wiki!
reference: 
1. http://www.ansoncheunghk.info/article/5-steps-install-multiple-apache-tomcat-instance-windows
2. https://www.linuxjournal.com/article/8561

By default, Apache Tomcat configured serval ports to run the service. For example,
1. Connector Port, 
2. Shutdown Port, 
3. AJP(Apache JServ Protocol) Connection Port & 
4. Redirect Port

In order to get multiple Tomcat run on a single machine, we need to configure the following ports on each instance.
Here are the ports we are going to use for the Apache Tomcat instances:

Apache Tomcat 1 (First Install one)
==================================
Connector Port: 8080 (Default)
Shutdown Port: 8005 (Default)
AJP Port: 8009 (Default)
Redirect Port: 8100 (Default)

Apache Tomcat 2
==================================
Connector Port: 8081
Shutdown Port: 8006
AJP Port: 8010
Redirect Port: 8101

Apache Tomcat 3
==================================
Connector Port: 8082
Shutdown Port: 8007
AJP Port: 8011
Redirect Port: 8102

Now we can go to the server.xml from /conf directory of your Tomcat folder. 
Change the following ports in the server.xml file.

Connector Port
This is the port where Apache Tomcat listen to HTTP request. 
Change it according to the Tomcat instance.
<connector port="8080" protocol="HTTP/1.1" connectionTimeout="20000" redirectPort="8443" />

Shutdown Port
This is the port used to shut down the Apache Tomcat. 
We have the change the port number by identifying the tag as following in server.xml.
<server port="8005" shutdown="SHUTDOWN">

AJP (Apache JServ Protocol) Connector Port
The Apache JServ Protocol (AJP) is a protocol that conducts inbound requests from a web server to an application server that sits behind the web server. We can identify this Port inside server.xml by checking the following tag.
<connector port="8009" protocol="AJP/1.3" redirectPort="8443" />


Redirect Port
Any redirection happening inside Apache Tomcat will happen through this port. In the server.xml, there are two places mentioned the redirectPort. We have the change in both places as well.
<connector port="8009" protocol="AJP/1.3" redirectPort="8443" />
<connector port="8100" protocol="HTTP/1.1" connectionTimeout="20000" redirectPort="8443" />

Once, you completed the configuration on above, the different instance of  Apache Tomcat should run on a different port.
