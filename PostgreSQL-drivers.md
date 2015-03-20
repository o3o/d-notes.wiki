## Progetti disponibili
Package       |	Vers.  | Auth           |   |Win?| Desc
--------------|--------|----------------|---|-----|--------------------
[db-postgresql](https://github.com/anton-dutov/db-postgresql) |	0.1.12 | Anton Dutov    | W |     | Associato con il pacchetto db
db 	      | 0.1.3  |                |   |     |vedi db-postgresql
[ddb](https://github.com/pszturmaj/ddb) 	      | 0.2.2  | Piotr Szturmaj | N | | Database access for D2. Currently, only PostgreSQL client.   |
dpq2 	      | 0.1.0  | Anton Gushcha (denizzzka)|   |     |Abbandonato in favore di [pgator](https://github.com/DSoftOut/pgator-backend)
[ddbc](https://github.com/buggins/ddbc) 	      | 0.2.10 | Vadim Lopatin (buggins)               |   |     |Non mi piace il codice (contiene comunque libpq.lib per windows)
arsd          |        | Adam Ruppe    | W |     |Si copiano i files
[derelict](https://github.com/DerelictOrg/DerelictPQ)          |        | Anton Gushcha    | W |     |

* **N** Nativo
* **W** Wrapper a libpq

## Compilare per Win32
La [procedura](https://github.com/o3o/d-notes/wiki/Using-external-libraries-on-Win32) e':
* Recuperare le librerie `libpq.dll` e `libint.dll`
* Ottenere l'_import library_  libpq.lib con implib
* Inglobare libpq.lib nel sorgente

### Recuperare la libreria
* Adam Ruppe nel [forum](http://forum.dlang.org/post/kmuxwgxpkcgqcyyrrpee@forum.dlang.org) fornisce la [libreria](http://arsdnet.net/dcode/pq.lib) gia' convertita.
* Da [buggins](https://github.com/buggins/ddbc): forse e' gia' convertito in COFF
* Dall'installazione di pgadmin (C:\Program Files\pgAdmin III\1.18\libpq.dll): e' statica o dinamica?

### Ottenere import library
Si deve usare implib da _Basic Utilities Package_:
```
implib [switches] libfile [ dllfile | deffile ]
```
e quindi:
```
implib /s libpq.lib libpq.dll 
```
oppure scaricarlo direttamente dal sito di [Adam Ruppe](http://arsdnet.net/dcode/pq.lib)

### Compilare con make
Il file `libpq.lib` va passato al compilatore come qualunque altra libreria.
Ad esempio usando arsd:
```
dmd src/arsd/*.d src/<myprj>/*.d libpq.lib -oftesr.exe
```
Infine  si deve copiare `libpq.dll` e `libint.dll` nella directory dell'eseguibile.
In Win32 Mars fornisce gia' un `make` ma non va tanto bene,  [GNu make ](http://gnuwin32.sourceforge.net/packages/make.htm) e' migliore.



### Compilare con dub
Si dovrebbe aggiungere al file dub
```json
"libs-posix": ["pq"],
"sourcePaths-windows-x86-dmd": ["lib"],
"sourceFiles-windows-x86-dmd": ["pq.lib"],
```
pero' non sembra funzionare.

(vedi [forum](http://forum.rejectedsoftware.com/groups/rejectedsoftware.dub/thread/799/) ed esempio)

### Nota per arsd
Il file `postgresql.d` di arsd contiene
```
pragma(lib, "pq");
```
e quando si compila per windows il linker genera un warning. Basta toglierlo oppure 
```
version(linux) {
pragma(lib, "pq");
}
```

## Riferimenti
- [Elenco nel forum](http://forum.dlang.org/thread/qphehyxbbvbmixrreado@forum.dlang.org)
- [Post di Ruppe](http://forum.dlang.org/post/kmuxwgxpkcgqcyyrrpee@forum.dlang.org)
