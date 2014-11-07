## Strumenti

* [htod](dlang.org/htod.html) converte gli header in d. Solo in win.

## Pagine wiki
* [Bind C to D](http://wiki.dlang.org/Bindings#C.2FC.2B.2B_to_D) non molto
  utile

## Gamedev
### [Parte 1](http://www.gamedev.net/blog/1140/entry-2254003-binding-d-to-c/)

### [Parte 2](http://www.gamedev.net/blog/1140/entry-2254108-binding-d-to-c-part-two/)
Tratta del linkage.

E' fondamentale conoscere quale calling convention e' usata dalla libreria di cui si fa il binding. 
La grande maggioranza delle librerie C utilizzare la convenzione di chiamata `cdecl` su ogni piattaforma. Le librerie di sistema di Windows piu' recenti utilizzano la convenzione di chiamata _stdcall_ (le librerie piu' vecchie usano la convenzione _pascal_). 

D fornisce a storage class _extern_ che definisce due cose: indica al
compilatore che la funzione non e' nel modulo corrente e specifica la `calling convention` tramite l'attributo `linkage`.
D fornisce i seguenti tipi:

- C
- C++
- D
- Windows
- Pascal
- System

per il binding in C si dovrà lavorare con _C_, _Windows_ e _System_.

Anche se io non ho intenzione di parlare specificamente di binding statico in questo post, i seguenti esempi utilizzano dichiarazioni di funzione, come si farebbe in un legame statico. Per le associazioni dinamiche, userete invece puntatori a funzione.

L'attributo C è utilizzato per funzioni che hanno la convenzione di chiamata `cdecl`. Se nessuna convenzione di chiamata è specificata nelle intestazioni C, è lecito ritenere che la convenzione di default è cdecl. Bisogna fare attenzione in quanto alcuni compilatori permettono di modificare la convenzione di chiamata predefinita tramite la riga di comando. Questo in pratica non è un problema, ma è una possibilità e si deve essere consapevoli di cio' se non si ha il controllo su come la libreria C viene compilata.
```
// In C
extern void someCFunction(void);

// In D
extern(C) void someCFunction();
```

L'attributo `Windows` viene utilizzato per funzioni che hanno la convenzione di chiamata `stdcall`. Nelle intestazioni C, questo significa che la funzione è preceduto da qualcosa come `__stdcall`, o una sua variante a seconda del compilatore. Spesso, questo è nascosto dietro una definizione. Ad esempio, le intestazioni di Windows utilizzano `WINAPI`, `APIENTRY`, e `PASCAL`. Alcune librerie di terze parti utilizzeranno le stesse oppure definisco le proprie.
```
// In C
#define WINAPI __stdcall
extern WINAPI someWin32Function(void);

// In D
extern(Windows) someWin32Function()
```

L'attributo `System` (`extern (System)`) è utile quando l'associazione a biblioteche, come OpenGL, che utilizzano la convenzione stdcall su Windows, ma cdecl su altri sistemi. Su Windows, il compilatore vede come `extern (Windows)`, ma su altri sistemi come `extern (C)`. La differenza è sempre nascosto dietro una definizione C.

```
// In C
#ifdef _WIN32
#include <windows.h>
#define MYAPI WINAPI
#else
#define MYAPI
#endif

extern MYAPI void someFunc(void);

// In D
extern(System) void someFunc();
```

Gli esempi sopra riportati sono solo esempi. In pratica, ci sono una varietà di tecniche utilizzate per decorare le dichiarazioni di funzione con una convenzione di chiamata. E 'importante esaminare a fondo le intestazioni e non fare ipotesi circa in cosa si traduce in realtà un un particolare `define`

Un utile dettaglio è quando si implementano le dichiarazioni di funzioni in D, non è necessario anteporre ognuno l'attributo extern. È possibile cio'e utilizzare un blocco di attributi in questo modo:

```
extern(C) {
	void functionOne();
	double functionTwo();
}

// O, se si preferisce
extern(C):
	void functionOne();
	void functionTwo();
```
## Da stringhe a char
```
string s;
char* c;

import std.string;
c = toStringz(s);
s = to!string(c);
```

## Forum 
### Call c from D
Domanda su [SO](http://stackoverflow.com/questions/10062750/call-cc-from-d-language)

### Using char*
E' una domanda nel [forum](http://forum.dlang.org/thread/fmaipqpgjhmnvbpkwxxy@forum.dlang.org) in cui si chiede come comportarsi con le stringhe

### Perche' non si puo' convertire string in const(char)*
[tratta dal forum](http://forum.dlang.org/thread/jslg97$2lku$1@digitalmars.com)

```
//unlink (const(char*))
void main() {
   // ok
   unlink("foo.txt");

   // failed
   string file = "bar.txt";
   unlink(file);
}
```
Risponde Davis: 

> Una stringa non e' `const char*`, e' un array (`immutable(char)[]`) e passare
> direttamente una stringa ad una funzione C e' __sbagliato__.

> Le stringhe in D **non** sono zero-terminated, mentre le stringhe _letterali_ si, quindi in tal caso la > stringa e' implicitamente convertita in un `const char*`, e il codice potrebbe funzionare, ma se la  
> stringa fosse stata creata da qualcosa di diverso da una stringa letterale, sarebbe _non_ 
> zero-terminated.

> std.string.toStringz converte una stringa in una striga zero-terminated. 
> La funzione deve diventare
> ```
> unlink(toStringz(file));
> ```

### How to handle pointer to `char` to `string` from C functions?

(http://forum.dlang.org/thread/iwafhlkhdclcukrbbnnk@forum.dlang.org)

Gary chiede come convertire _result_ in string nella seguente definizione:
```
char* result = func();
```

Ruppe risponde,
```
string r = to!string(result);
```

## Esempio

```
\\ In C https://github.com/D-Programming-Deimos/ZeroMQ/blob/master/C/zmq.h

ZMQ_EXPORT const char *zmq_strerror (int errnum);

```

## Struttura del progetto
Se la libreria e' _foo_ il nome puo' essere
- _food_
- _foo-d_
- _dfoo_
- _foo4d_

La struttura puo' essere 
```
C
   *.h
src
   C
     *.d
   food
     *.d
```