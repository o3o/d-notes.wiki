## Progetti disponibili
Package       |	Vers.  | Auth           |   |Win?| Desc
--------------|--------|----------------|---|-----|--------------------
[db-postgresql](https://github.com/anton-dutov/db-postgresql) |	0.1.12 | Anton Dutov    | W |     | Associato con il pacchetto db
db 	      | 0.1.3  |                |   |     |vedi db-postgresql
[ddb](https://github.com/pszturmaj/ddb) 	      | 0.2.2  | Piotr Szturmaj | N |     |
dpq2 	      | 0.1.0  | Anton Gushcha (denizzzka)|   |     |Abbandonato in favore di [pgator](https://github.com/DSoftOut/pgator-backend)
[ddbc](https://github.com/buggins/ddbc) 	      | 0.2.10 | Vadim Lopatin (buggins)               |   |     |Non mi piace il codice (contiene comunque libpq.lib per windows)
arsd          |        | Adam Ruppe    | W |     |Si copiano i files
[dpq](http://sourceforge.net/projects/dpq/?source=directory)|        | Adam Ruppe    | W |     |Si copiano i files

* **N** Nativo
* **W** Wrapper a libpq

## Compilare per Win32
Come indicato pag. 11  di _D Cookbook_:
* Recuperare la libreria pq.dll
* Convertire in libpq.lib con implib
* Inglobarlo nel sorgente

### Recuperare la libreria
* Da [buggins](https://github.com/buggins/ddbc): forse e' gia' convertito in COFF
* Dall'installazione di pgadmin (C:\Program Files\pgAdmin III\1.18\libpq.dll): e' statica o dinamica?

### Convertire
Si deve usare implib da _Basic Utilities Package_:
*  [eseguibili](http://ftp.digitalmars.com/bup.zip)
*  [help] (http://www.digitalmars.com/ctg/implib.html)


### Inglobarlo
Si dovrebbe aggiungere al file dub
```json
"libs-posix": ["pq"],
"sourcePaths-windows-x86-dmd": ["lib"],
"sourceFiles-windows-x86-dmd": ["pq.lib"],
```
pero' non sembra funzionare.

(vedi [forum](http://forum.rejectedsoftware.com/groups/rejectedsoftware.dub/thread/799/) ed esempio 

## Riferimenti
[Elenco nel forum](http://forum.dlang.org/thread/qphehyxbbvbmixrreado@forum.dlang.org)
