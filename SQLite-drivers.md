## Progetti disponibili
Package       |	 Auth          | Win? | Desc
--------------|----------------|------|--------------------
[arsd](https://github.com/adamdruppe/misc-stuff-including-D-programming-language-web-stuff)| Adam Ruppe     |  Y   | Si copiano i files sqlite3.d e database.d
[DSQLite](https://github.com/bioinfornatics/DSQLite) | bioinfornatics |      | Licenza GPL
[SQLite3-D](https://github.com/bayun/SQLite3-D) | bayun |      | 
[d2sqlite3](https://github.com/biozic/d2sqlite3) | biozic |      |
[sqlite4d](https://github.com/yasuhiro1988/sqlite4d) | yasuhiro|  | 

## Compilare per Win32
La [procedura](https://github.com/o3o/d-notes/wiki/Using-external-libraries-on-Win32) e':
* Recuperare la libreria sqlite3.dll
* Ottenere l'_import library_  sqlite3.lib con implib
* Inglobare sqlite3.lib nel sorgente

### Recuperare la libreria
La versione 3.8.6 per processori 32bit x86 con API Win32 (ottobre 2014)  e' [nel sito sqlite](http://sqlite.org/2014/sqlite-dll-win32-x86-3080600.zip)

### Ottenere import library
Si deve usare implib da _Basic Utilities Package_:
```
implib /s sqlite3.dll sqlite3.lib
```

### Compilare con make
Il file `sqlite3.lib` va passato al compilatore come qualunque altra libreria.
Ad esempio usando arsd:
```
dmd src/arsd/*.d src/<myprj>/*.d sqlite3.lib -ofsqlite_test.exe
```
Infine  si deve copiare `sqlite3.dll` nella directory dell'eseguibile

### Compilare con dub
Si dovrebbe aggiungere al file dub:
```json
"sourcePaths-windows-x86-dmd": ["lib"],
"sourceFiles-windows-x86-dmd": ["sqlite3.lib"],
```
## Compilare per Linux
Generalmente si devono passare al  linker le librerie `sqlite3` e `dl`:
```
dmd -L-ldl -L-lsqlite3 ...
```

## Riferimenti
[Elenco nel forum](http://forum.dlang.org/thread/qphehyxbbvbmixrreado@forum.dlang.org)
