Se non si indica nessun `align`, il comportamento puo' essere strano.
Ad es. questo
```
struct X {
   char a;
   int b;
   char c;
   int d;
   char e;
}
```
e' prevedibile:

 0 | 1 | 2 | 3 | 
 --- | --- | --- | --- |
 a | # | # | # | 
 b | b | b | b | 
 c | # | # | # | 
 d | d | d | d | 
 e | # | # | # |


mentre questo
```
struct Y {
   char a;
   int b;
   char c;
   char d;
} 
```
e' strano:

 0   | 1   | 2   | 3   
 --- | --- | --- | --- 
 a   | #   | #   | #   
 b   | b   | b   | b   
 c   | d   | #   | #

Sembra che i bytes non siano posizionati nel posto corretto.

In realta', come descritto nella [documentazione](http://dlang.org/attribute.html#align)

> l' allineamento per i campi di un aggregato non influenza l'allineamento dell'aggregato stesso - 
> che è invece influenzato dall'impostazione dell' `align` esterno dell'aggregato.

Infatti 
```
struct Y {
 ...
```

e' equivalente a 
```
align(4) struct Y {
 ...
```
ed e' intera struttura allineata per 4, ad esempio
```
struct YY {
  Y x;
  Y y;
}
```

 0   | 1   | 2   | 3   
 --- | --- | --- | --- 
 x.a   | #   | #   | #   
 b   | b   | b   | b   
 c   | d   | #   | #
 y.a   | #   | #   | #   
 b   | b   | b   | b   
 c   | d   | #   | #

Se invece si scrive

```
struct Y_4 {
   align(4):
   char a;// pos. all'offset 0
   int b; // pos. all'offset 4
   char c;// pos. all'offset 8
   char d;// pos. all'offset 12? adesso si!
}
```
allora sono i campi interni allineati per 4

## Riferimenti
* [forum](http://forum.dlang.org/post/fxdsmquemcuxmjmxxohk@forum.dlang.org)