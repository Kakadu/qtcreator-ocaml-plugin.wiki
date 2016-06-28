Welcome to the qtcreator-ocaml-plugin wiki!

Need to compile qtcreator from sources. [Official manual](https://wiki.qt.io/Building_Qt_Creator_from_Git)

How to speedup compilation by disabling some plugins.

````
diff --cc src/plugins/plugins.pro
index a69da75,b8b10ea..0000000
--- a/src/plugins/plugins.pro
+++ b/src/plugins/plugins.pro
@@@ -34,28 -23,13 +26,11 @@@ SUBDIRS   = 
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
-     qmlprofiler \
-     updateinfo \
      welcome
  
  DO_NOT_BUILD_QMLDESIGNER = $$(DO_NOT_BUILD_QMLDESIGNER)

````
