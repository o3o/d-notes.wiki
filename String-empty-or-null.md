Come verificare in modo corretto se una stringa e' null or empty.

## Prima soluzione
```
if(myString.length == 0) {}
```

## Seconda soluzione
```
import std.array;
....
if (myString.empty) {}
```

## Nota
Sia che la stringa sia nulla oppure vuota, entrambi i metodi ritornano `true`

Ad esempio se consideriamo la stringa vuota:

```
string emptyString = "";
```
non e' nulla:
```
assert(emptyString !is null);
```
... ed ha lunghezza zero:
```
assert(emptyString.length == 0);
```
...ed e' vuota:
```
// necessario std.array
assert(emptyString.empty);
```
e fino a qui e' tutto logico.

Proviamo ora con una stringa nulla:
```
string nullString = null;
```

una stringa nulla e' nulla (De Lapalisse)
```
assert(nullString is null);
```
a differenza di C# leggere la lungezza di una stringa nulla non genera errore:
```
assert(nullString.length == 0);
```
inoltre e' comunque vuota:
```
assert(nullString.empty);
```

## Spiegazione
([tratta dal forum](http://forum.dlang.org/post/ezrvyhbzuwfcfdqcrapk@forum.dlang.org))
Le stringhe in D sono solo `immutable (char) []` ... cioe' un semplice array di
caratteri immutabili. 
Tutti gli array sono solo (essenzialmente) 
```D
struct Arr(T) { 
  T* ptr; 
size_t length; 
}
```
... e questo è diverso da C# in cui
String è in realtà una classe. Così, quando si parla di `stringa s =
null; `, la struttura sarà qualcosa del tipo
```
ptr = null; length = 0;
```

Cioe' e' ancora possibile ottenere la lunghezza di un "nulled out string" (o di qualsiasi
array del resto). Ovviamente in C#, leggere la lunghezza di una stringa nulla  genera una eccezione in quanto si tratta di una classe.

Quando si vuole in D verificare l'eguaglianza di due array,
in realta' si sta controllando se hanno tutti gli  elementi uguali (quindi,
avere `ptr` diversi è irrilevante). Banalmente
qualunque coppia di stringhe con lunghezza 0 sono uguali, quindi in D, ci sono 4 miliardi
di stringhe vuote uguali (in modalità a 32 bit,  2^64 a 64 bit ovviamente).

Quindi, se volete una stringa vuota, è possibile eseguire una qualsiasi delle:
```D
s = null;
s.length = 0;
s = "";
```


e andrà tutto bene.

Le stringhe in d
strings in D are just `immutable(char)[]` ... a simple array of 
immutable chars. All arrays are just (essentially) `struct Arr(T) 
{ T* ptr; size_t length; }` ... so this differs from C# where 
String is actually a class. So, when we talk about `string s = 
null;`, the structure would look like `ptr = null; length = 0`. 
You can still get the length out of a "nulled out string" (or any 
array type for that matter). Obviously in C#, that'd give you a 
null pointer exception since it's a class.

When you compare equality between two different arrays in D, 
you're checking for if they have all of the same elements (thus, 
ptr being different between two arrays is irrelevant). Trivially 
any two strings with length 0 are equal, so there are 4 billion 
equivalent empty strings in D (in 32-bit mode, and 2^64 in 64 bit 
mode, of course).

So, if you want an empty string, you can do any one of:

`s = null;`
`s.length = 0;`
`s = "";`

and you'll be fine.

## Riferimenti
* [What is the correct way to test for an empty string?](http://forum.dlang.org/thread/airencixtruqcagfyvgu@forum.dlang.org#post-mailman.118.1374090368.22075.digitalmars-d-learn:40puremagic.com).
* [Does D has C#'s string.Empty?](http://forum.dlang.org/post/ruwzspnunatpmhoqglns@forum.dlang.org)
* Progetto di esempio [string_empty](https://github.com/o3o/d-notes/tree/master/string_empty/app.d)
