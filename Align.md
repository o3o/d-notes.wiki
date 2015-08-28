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


