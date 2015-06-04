# Nomeclatura
Derelict usa la seguente convenzione sui nomi.
Supponiamo che la libreria in C si chiami `fun.so`. 
Allora il progetto derelict e' cosi' strutturato:
```
+ DerelictFun
   + src
      + derelict
         + fun
             fun.d
```

Il modulo `fun.d` ha nome
```D
module derelict.fun.fun;
```

La libreria generata e'
```
libderelict-fun.a
```
