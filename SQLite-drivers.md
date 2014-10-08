## Progetti disponibili
Package       |	 Auth          | Win? | Desc
--------------|----------------|------|--------------------
[arsd](https://github.com/adamdruppe/misc-stuff-including-D-programming-language-web-stuff)| Adam Ruppe     |  Y   | Si copiano i files sqlite3.d e database.d
[DSQLite](https://github.com/bioinfornatics/DSQLite) | bioinfornatics |      | Licenza GPL
[SQLite3-D](https://github.com/bayun/SQLite3-D) | bayun |      | Un po' datata senza esempi
[d2sqlite3](https://github.com/biozic/d2sqlite3) | Nicolas Sicard biozic |      | In dub
[sqlite4d](https://github.com/yasuhiro1988/sqlite4d) | yasuhiro|  | 

## Esempio
### arsd
```
   Database db = new Sqlite("../db/ldg.sqlite");
   ResultSet result = db.query("select id, name, surname, year_of_birth from
         athlete limit 2;");

   foreach(Row line; result) {
      writefln("%s %s", line[0], line["name"]);
      At a = At();
      a.id = to!(long)(line["id"]);
      a.name = to!string(line["name"]);
      a.surname = to!string(line["surname"]);
      a.yob = to!int(line["year_of_birth"]);
      writeln(a);
      writeln("ToAA       : ",line.toAA); // restituisce una hash column:value
      writeln();
   }
```
### Biozic
```
   Database db = Database("../db/ldg.sqlite");
   Query result = db.query("select id, name, surname, year_of_birth from athlete limit 2;");

   foreach(Row line; result.rows) {
      // line[0] e' un Column
      writeln(typeof(line[0]).stringof);

      writefln("%s %s", line[0], line["name"]);

      At a = At();
      a.id = line["id"].get!long();
      a.name = line["name"].get!string;
      a.surname = line["surname"].get!string();
      a.yob = line["year_of_birth"].get!int();
      writeln(a);
   }
```	
* Il metodo `query` ritorna una struttura `Query`
* `Query` ha un insieme di `Row`
* Per ciascuna riga la colonna e' accessibile tramite l'indice o il nome e il valore tramite `get`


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
Infine  si deve copiare `sqlite3.dll` nella directory dell'eseguibile.
In Win32 Mars fornisce gia' un `make` ma non va tanto bene,  [GNu make ](http://gnuwin32.sourceforge.net/packages/make.htm) e' migliore.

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
