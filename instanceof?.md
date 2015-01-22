Come testare se un oggetto e' una istanza di una classe?
Si utilizza cast
```D
if (cast(Class)obj) {
  ...
}
```

oppure 
``` D
if (typeid(obj) == typeid(Class)) {
...
}
```

oppure creare un wrapper:
```D
bool instanceof(A, B)(B value) {
   return cast(A)value ? true : false;
}
```
oppure da [d-idioms](http://p0nce.github.io/d-idioms/#Falsey-values)
```D
// Equivalent for Java's instanceof
if (auto derived = cast(Derived)obj) {
    // derived only defined in this scope
    doStuff(derived);
}
```

Infine si puo' creare una funzione generica che ritorna l' instanza:

```D
T instanceof(T)(Object o) if(is(T == class)) {
   return cast(T)o;
}
```
Vedi [forum](http://forum.dlang.org/post/gyfofjdfzjzmkbsygqsf@forum.dlang.org).

