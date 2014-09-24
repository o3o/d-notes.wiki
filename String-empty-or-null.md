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
Sia che la stringa sia nulla oppure vuota, i due metodi ritornano `true`

Se si esegue il test:

```
string emptyString = "";
```
una stringa vuota non e' nulla...
```
assert(emptyString !is null);
```
 ... ha lunghezza zero...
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
A differenza di C# leggere la lungezza di una stringa nulla non genera errore:
```
assert(nullString.length == 0);
```
inoltre e' comunque vuota:
```
assert(nullString.empty);
```

## Riferimenti
* [forum](http://forum.dlang.org/thread/airencixtruqcagfyvgu@forum.dlang.org#post-mailman.118.1374090368.22075.digitalmars-d-learn:40puremagic.com).
* progetto [string_empty](https://github.com/o3o/d-notes/tree/master/string_empty/app.d)
