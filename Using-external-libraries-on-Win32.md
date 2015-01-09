## Premessa
Da [wiki](https://en.wikipedia.org/wiki/Dynamic-link_library#Import_libraries)
> Una libreria statica convenzionale e' aggiunta al programma chiamate durante il linking:
se due programmi chiamano la stessa routine, la routine è inclusa in entrambi i programmi. Con il _dynamic linking_ invece, il codice condiviso viene inserito in un unico file separato. 
I programmi che chiamano questo file sono collegati ad esso durante l'esecuzione ed e' il sistema operativo che esegue il collegamento.

Quindi una libreria statica (`lib`) e' aggiunta all'eseguibile durante il linking, mentre una libreria dinamica (`dll`) e' caricata a run-time e non e' parte dell'eseguibile.

## Import library
(tratto da [How does the Import Library work?](http://stackoverflow.com/questions/3573475/how-does-the-import-library-work-details#3573527))

Talvolta pero' associate alle dll vi sono dei file lib.

Il collegamento a un file `dll` può avvenire _implicitamente_ durante il linking, o _esplicitamente_ in fase di esecuzione. In entrambi i casi, la `dll` e' caricata nello spazio di memoria dei processi e tutti i suoi _entry point_ esportati sono disponibili per l'applicazione.

Per usare il modo esplicito, l'applicazione deve usare `LoadLibrary()` e `GetProcAddress()` per caricare manualmente la `dll` e ottenere i puntatori alle funzioni da chiamare.
Se invece si vuole usare il modo implicito, allora e' necessaria una **import library** che contiene una mappatura (stub) di tutti gli entry point delle funzioni della `dll`. Questa mappa e' aggiornata all'avvio del processo.

> Questi stub devono venire da qualche parte, e nel toolchain Microsoft provengono da una speciale forma di file LIB chiamato _import library_. 
Il .LIB  è di solito compilato insieme alla `dll`, e contiene uno stub per ogni funzione esportata dalla `dll`.

## Procedura
E' trattato nel cap. 1 pag. 10 di _D Cookbook_.

Supponiamo di possedere una libreria dinamica `myfile.dll`. Il primo passo e' creare _import library_. Per fare cio' si usa `implib`:

``
implib /s myfile.lib myfile.dll
``

L' _import library_ ottenuta deve essere passata al compilatore `dmd` in modo che la _mappa_ delle funzioni della dll sia nota. Ovviamente e' necessaria anche la dll che contiene l'implementazione delle funzioni.

Se invece  si possiede gia' l'_import library_, allora e' necessario convertire il formato **COFF** del file _lib_ nel formato **OMF** accettato da `dmd`.

## Riferimenti
* [How does the Import Library work?](http://stackoverflow.com/questions/3573475/how-does-the-import-library-work-details#3573527)
* [Eseguibile implib](http://ftp.digitalmars.com/bup.zip)
* [Help implib](http://www.digitalmars.com/ctg/implib.html)