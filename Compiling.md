# You will need...
AlephERP repo include all libraries (all of them GPL or Apache Licenses includes in order to help you) needed to compile.

AlephERP is a Qt application, so you will need at least, Qt on 5.4.2 version (but is compatible from 5.0).

# Configure your project path
AlephERP needs Qt translations files. That is because they will be used and packed on resource files. If you are in Linux, and $ALEPHERPPATH is where AlephERP source paths are, and $QTDIR is where Qt binary files are, then you can do

> mkdir $ALEPHERPPATH/src/translations
> ln -s $QTDIR/translations $ALEPHERPPATH/translations/5

# Configure Project
Open config.pri file, and ensure that modules sections looks like this

> # Módulos
ADVANCEDEDIT=Y
USEQSCINTILLA=Y
OPENRPTSUPPORT=Y
DEVTOOLS=Y
SMTPBUILTIN=N
PRINTINGERPSUPPORT=N
CLOUDSUPPORT=N
LOCALMODE=N
FIREBIRDSUPPORT=N
DOCMNGSUPPORT=N
USELIBMAGIC=N
STANDALONE=N
USEWEBSOCKETS=N
FORCETOUSECLOUD=N
WIASUPPORT=N
JASPERSERVERSUPPORT=N
BARCODESUPPORT=Y
QTDESIGNERBUILTIN=N
QTSCRIPTBINDING=N
TESTPARTS=N
# Puede ser, xbase64, xbase2 o dbase-code
DBASELIBRARY=dbase-code
LINUX32BITS=N

VMIMESMTPSUPPORT=N
POCOSMTPSUPPORT=N
QXTSMTPSUPPORT=N
CSSMTPSUPPORT=N
