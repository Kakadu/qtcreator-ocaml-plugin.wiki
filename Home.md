Welcome to the qtcreator-ocaml-plugin wiki!

### Planned features (unordered)
* Errors highlight using `ocamlmerlin`
* Syntax highlight
* Smart code completion
* Go to the definition (**not implemented** in the RubyCreator plugin)
* Navigation to functions in the outline (**not implemented** in the RubyCreator plugin)

### Why ocaml plugin is required?

### Building qt-creator from source

Need to compile qtcreator from sources. [Official manual](https://wiki.qt.io/Building_Qt_Creator_from_Git)

How to speedup compilation by disabling some plugins.

````
diff --cc src/plugins/plugins.pro
index a69da75,b8b10ea..0000000
--- a/src/plugins/plugins.pro
+++ b/src/plugins/plugins.pro
@@@ -34,28 -23,13 +26,12 @@@ SUBDIRS   = 
      genericprojectmanager \
      qmljseditor \
      qmlprojectmanager \
-     glsleditor \
      pythoneditor \
-     mercurial \
-     bazaar \
      classview \
      tasklist \
-     analyzerbase \
      qmljstools \
      macros \
-     remotelinux \
-     android \
-     valgrind \
-     todo \
-     qnx \
-     clearcase \
-     baremetal \
-     ios \
-     beautifier \
-     modeleditor \
-     qmakeandroidsupport \
-     winrt \
 +    qmlprofiler \
-     updateinfo \
      welcome
  
  DO_NOT_BUILD_QMLDESIGNER = $$(DO_NOT_BUILD_QMLDESIGNER)
diff --git a/src/tools/tools.pro b/src/tools/tools.pro
index fe9f3a7..a31b92f 100644
--- a/src/tools/tools.pro
+++ b/src/tools/tools.pro
@@ -5,7 +5,6 @@ SUBDIRS = qtpromaker \
      sdktool \
      valgrindfake \
      3rdparty \
-     qml2puppet \
      buildoutputparser
 
 win32 {
````

Building Ruby plugin

    qmake ruby.pro QTC_SOURCE=`pwd`/../qt-creator QTC_BUILD=`pwd`/../qt-creator-build 


