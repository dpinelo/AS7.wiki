# You will need...
AlephERP is a Qt application, so you will need Qt5 (version 5.4.2 is desired, but is compatible from 5.0).

AlephERP repository includes all libraries (all of them GPL or Apache Licenses includes in order to help you) that you will need to compile the application.

# Configure your project path
AlephERP needs Qt translations files. That is because they will be used and packed on resource files. If you are in Linux, and $ALEPHERPPATH is where AlephERP source paths are, and $QTDIR is where Qt binary files are, then you can do

> mkdir $ALEPHERPPATH/src/translations
> ln -s $QTDIR/translations $ALEPHERPPATH/translations/5

# Configure Project
Open config.pri file, and ensure that modules sections looks like this

> ADVANCEDEDIT=Y

> USEQSCINTILLA=Y

> OPENRPTSUPPORT=Y

> DEVTOOLS=Y

> QTSCRIPTBINDING=Y

No other modules are needed (they are not on this repository).

# Compiling
You can use QtCreator to compile (open alepherp.pro) or line command, with

> qmake alepherp.pro

> make

Results will be placed on build folder inside your source root path.


