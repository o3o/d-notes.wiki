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
Questo ritorna l' instanza:

```D
T instanceof(T)(Object o) if(is(T == class)) {
   return cast(T)o;
}
```
Vedi [forum](http://forum.dlang.org/post/gyfofjdfzjzmkbsygqsf@forum.dlang.org).

