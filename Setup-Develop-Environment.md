1. LogpieShopping use eclipse as our IDE.
To down load the eclipse: https://www.eclipse.org/downloads/  (The first one: Eclipse IDE for Java Developers)
2. Install tomcat, and eclipse J2EE plug-in for web project.
Tomcat: http://tomcat.apache.org/download-70.cgi  Download tomcat7.0 core
Eclipse J2EE plugin: Help=>Install New Software=> Add the following address:Luna - http://download.eclipse.org/webtools/repository/luna =>choose WTP 3.6.2 and WTP SDK 3.6.2

3. LogpieShopping use gradle as our build system to manage all the dependencies on SprintMVC.
We create a gradle wrapper in our project, so you don't really need to install Gradle for your self.
You can run 
`./gradlew build` to build the project
`./gradlew eclipse` to build the necessary eclipse project dependencies so that the project won't contain error in eclipse.
After `./gradlew build` it will build the .war file (in directory build/libs/LogpieShopping-<version>.war) to be ready to deploy on remote or local tomcat instance.

4. From v2.0, Logpie started to use Hibernate as our relationship database access tool.
First thing, we need to install eclipse hibernate tool (now integrated in JBoss)
Open eclipse, Help => Eclipse Marketplace => search "Hibernate" => Install JBoss
http://www.jitendrazaa.com/blog/java/hibernate/step-by-step-hibernate-tutorial-using-eclipse-wtp/

5. Note: when you setup hibernate sql connection. MAMP's mysql default port is 8889 instead of 3309
5. Generating DAO classes using Hibernate:
https://my.oschina.net/u/1273696/blog/378631