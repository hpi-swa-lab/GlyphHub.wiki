[Plug-Ins in Squeak]( http://wiki.squeak.org/squeak/1448)

Stand 2006

- built-in oder external
- Reihe von mandatory init Methoden
- built-in plugins haben naming conventions (zb foo_methode statt methode)
- list of exports in sqNamedPrims.h (automatisch generiert, nicht anfassen), platform.export (eigenes, was nicht im vorigen ist)
- extra Funktionen und Entry Points damit verschiedene Module mit einander arbeiten können
- unloading/preloading functions

[How to create plug-ins](http://wiki.squeak.org/squeak/356)

Stand 2008

- Slang is a subset of smalltalk that is auto-translateable to squeak
- VMMaker ist ein external package on squeakmap

[VMMaker](http://wiki.squeak.org/squeak/vmmaker)

Stand 2015

- at last a tool to help the oppressed masses (= create plug-ins)

[UI von VMMaker](http://wiki.squeak.org/squeak/2444)

Stand 2006

- Bedienungsanleitung

[VMMaker Download](http://source.squeak.org/VMMaker/)

- Download




Fehlerquellen bei plugin Erstellung
-------------------------------------
- wenn Fehler bei .obj, Rebuild (= altes obj löschen)
- c Index beginnt bei 0

Squeak Objects
-----------------
- different kinds
- variable size, constant size

String plugin-c
----------------
- example at sslplugin
- String variabel lang, definiert über Start und Länge
- genau genommen nicht "String", sondern Anzahl von bytes (UTF-8 is the way to go)
- ByteStrings, WideStrings