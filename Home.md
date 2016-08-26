There you can find some thoughts about rewriting RubyCreator plugin to use QtCreator as OCaml IDE.

### In short

RubyCreator is a QtCreator plugin for Ruby language which uses Rubocop as a backend for analyzing Rube source code. The minimal goal is to replace Rubocop by OCamlMerlin and fix RubyCreator to get a new plugin (CamlCreator, for example) which turns QtCreator to IDE for OCaml language. OCamlCreator should use OCamlMerlin as a backend for analyzing OCaml code.

### Tesaurus
TODO

### Planned features
1. For the first prototype
  * Syntax highlight (should be already implemented)
  * Errors highlight using [ocamlmerlin](https://github.com/the-lambda-church/merlin/). We should be able to edit file in editor, save it and after that merlin should refresh diagnostics (errors and warnings) in editor widget.
2. Further extending
  * Go to the definition (**not implemented** in the RubyCreator plugin but I **really** want this)
  * Showing type of a value under cursor (can be done as floating window or in another manner).
  * Smart code completion (not only _words in current file_, something more intelligent.
  * Navigation to functions in the outline (**not implemented** in the RubyCreator plugin)
  * [Language server protocol](https://github.com/Microsoft/language-server-protocol)
3. Interesting tasks
  * Context based indentation. [Like described there.](https://github.com/ocsigen/tyxml/issues/122)
  * I can't find slides where I seen it but there is a work as Ms Visual Studio IntelliSense extensions where guys present another way for Ctrl-Space interaction: you specify arguments used by function, IDE investigates its types and finds in the environment suitable functions which could be applied on this arguments.

### Why ocaml plugin is required?

[Very long thread](https://sympa.inria.fr/sympa/arc/caml-list/2015-08/msg00181.html) which have started as *We need richer standard library* and finished as *We actually need intellisense*.

[Guy was looking for noob-friendly OCaml IDE...](https://sympa.inria.fr/sympa/arc/caml-list/2016-05/msg00040.html) Don't really understand what is the result of this search...

### How to study ocamlmerlin?

[Main github repo](https://github.com/the-lambda-church/merlin/). [Wiki](https://github.com/the-lambda-church/merlin/wiki). [Communication protocol](https://github.com/the-lambda-church/merlin/blob/master/doc/dev/PROTOCOL.md).

At the moment merlin supports a number of editors (see wiki). Under the hood editor starts `ocamlmerlin` process and communicates with it by reading and writing messages to stdin. Two message formats are supported: LISP-like s-expressions and JSON.

**How to investigate message format without looking into OCaml code?**

This is a dump of communication protocol (s-expressions) between Emacs and merlin.
````
➜  ~ sudo strace -p `pidof ocamlmerlin` -e trace=read,write -s 256
strace: Process 27938 attached
read(0, "((assoc) (context auto \"/home/kakadu/asp/ggole-alist/alist.ml\") (query tell start at ((assoc) (line . 34) (col . 53))))\n", 1024) = 120
write(1, "(\"return\" ((assoc) (cursor (assoc) (line . 32) (col . 11)) (marker . false)))\n", 78) = 78
read(0, "((assoc) (context auto \"/home/kakadu/asp/ggole-alist/alist.ml\") (query tell source-eof \" list\n\n  let rec find : type a . a key -> t -> a value option1  =\n    fun key -> function\n      | Nil -> None\n      | Cons (k, v, rest) ->\n        match E.eq key k with"..., 1024) = 1024
read(0, "t\n  type 'a key = 'a ty\n  type 'a value = 'a\n  let eq : type a b . a key -> b key -> (a, b) eq =\n    fun a b ->\n    match a, b with\n    | Int, Int -> Eq\n    | Float, Float -> Eq\n    | String, String -> Eq\n    | _, _ -> NEq\nend\n\nmodule X = Make (M)\n\nlet zer"..., 1024) = 337
write(1, "(\"return\" ((assoc) (cursor (assoc) (line . 93) (col . 0)) (marker . false)))\n", 77) = 77
read(0, "((assoc) (context auto \"/home/kakadu/asp/ggole-alist/alist.ml\") (query errors))\n", 1024) = 80
write(1, "(\"return\" (((assoc) (type . \"type\") (start (assoc) (line . 34) (col . 40)) (end (assoc) (line . 34) (col . 55)) (valid . true) (message . \"Error: Unbound type constructor option1\"))))\n", 184) = 184
````

In last two lines you can see as merling gets message about querying erros and returns error `Error: Unbound type constructor option1`.

[Source of merlin where it deals with input messages.](https://github.com/the-lambda-church/merlin/tree/master/src/frontend)

### Studying sources of RubyCreator plugin.

Under the hood [RubyCreator](https://github.com/hugopl/RubyCreator) seems to use Rubocop to get error messages in the ruby files. Communication with rubocop process is mostly done in the class `RubocopHighlighter`. In the end of `RubocopHighlighter::run` it sends some queries to rubocop and in the `RubocopHighlighter::processRubocopOutput` gets rubocop output and hightlight it in the IDE.

Changing rubocop to ocamlmerlin and changing message format to the JSON should be rather straightforward task.

### Installing rubocop

    gem install --user-install rubocop

**Don't forget to add ~/.gem/ruby/2.3.0/bin to PATH** 


### Building RubyCreator plugin
We need to specify right `QTC_SOURCE` and `QTC_BUILD` variables to build a any plugin for QtCreator. **Paths on your machine can be different!** I mean it.

From terminal
````
qmake ruby.pro QTC_SOURCE=`pwd`/../qt-creator QTC_BUILD=`pwd`/../qt-creator-build 
````

In QtCreator: Go to Projects -> Build -> qmake -> Additional arguments and add
`QTC_SOURCE=/home/username/prog/qt-creator QTC_BUILD=/home/username//qt/qt-creator-build`


N.B. Environment variables may depend on your directory structure.

### Getting Qt5

[Some wiki](https://wiki.qt.io/Install_Qt_5_on_Ubuntu)

### Building QtCreator from source

We need to compile qtcreator from sources because QtCreator plugins require this. [Official manual](https://wiki.qt.io/Building_Qt_Creator_from_Git)

We can speedup compilation of QtCreator by disabling some plugins. There are some problems with QtCreator compilation when parallel threads > 1 but with `make -j1` it should compile fine. Even on Windows (I checked).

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




