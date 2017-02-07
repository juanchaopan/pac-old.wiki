Unzip it.

Look at the it's folder hierarchy structure
![](https://raw.githubusercontent.com/p8499/raw/master/generated-a.png)

 * **/build.gradle**<br/>
Android Studio module build.gradle

 * **/src/main/AndroidManifest.xml**<br/>
Android Studio module manifest file

* **/src/main/java/{yourpackage}/***<br/>
Common utils and classes

* **/src/main/java/{yourpackage}/bean/***<br/>
Java bean, particularly for android, for each module

* **/src/main/java/{yourpackage}/mask/***<br/>
Mask class for each module

* **/src/main/java/{yourpackage}/view/***<br/>
They are the view interfaces in MVP pattern. Each module has two view: XxxView or XxxListView.<br/>
The time front-end developers create either activities or fragments, should trying efforts to implement the proper view.