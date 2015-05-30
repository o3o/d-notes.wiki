La parola chiave `is` puo' essere usata sia come espressione che come operatore binario

## is expression
E' descritta in TDPL 2.3.4.3 (pag. 48) in **DSpec** cap. 10 pag. 159.

* `is(T)` verifica se il tipo `T` esiste
* `is(T1 = T2)` ritorna true se T1 e' identico a T2
* `is(T1: T2)` ritorna true se T1 e' identico a T2 o T1 e' convertibile in T2

## identity expression
```
a is b
```

E' un operatore di confronto che confronta l' `identita'`  e restituisce `true` se i due elementi si riferiscono allo stesso oggetto.

E'  descritto in **TDPL** 2.3.12.1 pag.56 e in **DSpec** pag.133

* Due classi sono identiche (quindi `a is b` ritorna `true`) se i riferimenti ad `a` e `b` sono gli stessi, se cioe' `a` e `b` sono nomi differenti per lo stesso oggetto
* Due `struct` sono identiche se i loro bits sono uguali
* Due array statici o dinamici sono identici se hanno lo stesso numero di elementi e gli stessi elementi
* Per gli altri tipi e' uguale a `==`

I test sono nel progetto [is_expression](https://github.com/o3o/d-notes/tree/master/is_expression)



