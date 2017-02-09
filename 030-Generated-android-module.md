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
These are the view interfaces in MVP pattern. Each module has two view: XxxView or XxxListView. The time front-end developers create either activities or fragments, should trying efforts to implement the proper view.

* **/src/main/java/{yourpackage}/stub/***<br/>
These are the model classed in MVP pattern. Each module has a XxxStub class providing the following methods to interconnect with back-end server. 
 * RESTful methods: Get, Add, Update, Count, Delete and Query
 * Attachment methods: downloadAttach, uploadAttach, deleteAttaches, listAttaches
All methods returns RxJava2 **Flowable** object.

* **/src/main/res/values/strings.xml**<br/>
app_name

To use the generated Android module,
* Create a new project in Android Studio and set minSdkVersion to at least 9
* Edit build.gradle file in app module
```gradle
android {
        defaultConfig {
            // when targetCompatibility and sourceCompatibility set to 1.8, jackOptions must be enabled
            jackOptions {
                enabled true
            }
        }
    // optional but recommended to set to 1.8 to use lambda expression
    compileOptions {
        targetCompatibility 1.8
        sourceCompatibility 1.8
    }
    //required, since Jackson JSON library has conflicts on license file
    packagingOptions {
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/LICENSE.txt'
    }
}
//...
```
* On Android Studio IDE, click File -> New -> Import Module, then select the folder you unzip PAC generated android module.

Usually, you need to add the following to the imported android module:
* **/src/main/java/{yourpackage}/stub/{anyname}.java**<br/>
Additional stubs (typically, signin/signout functions)