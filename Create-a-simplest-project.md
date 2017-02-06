
* Download and install a Java Web Server (for eg., Tomcat 8.x)
* Download and install Gradle
* Download PAC source
* Build PAC with gradle
```gradle
gradle build
```
* Copy /pac/build/libs/pac.war into Web Server (if you use Tomcat, copy it into /webapps)
* Open web browser and visit **http://server:port/pac/project**
* You'll see PAC Workbench page
![](https://raw.githubusercontent.com/p8499/raw/master/myproject.png)
* Download [MyProject.txt](https://raw.githubusercontent.com/p8499/raw/master/MyProject.txt)
* On the top-right of the page, click **Source -> Upload**, and choose **MyProject.txt** you downloaded
* OK, as you can see the simplest project **MyProject** is loaded, you can use the menu button **Build Project -> Download J2EE Project** or **Build Project -> Download Android Project**
