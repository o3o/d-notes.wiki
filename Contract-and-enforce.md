Il dubbio e' il seguente:
Se _in_ e' eliminato nella versione release, ha senso metterci al suo interno _enforce_? 

In app.d si vedono i vari casi.

Se si compila con `-release`, le parti _in_ spariscono e anche quindi i controlli che si fanno in essi.
Quindi  e `enforceInsideIn` sono eseguite 

func                 |   debug | release
---------------------| ------- | ---------
`enforceInsideIn`    | NO      |  SI
`assertInsideIn`     | NO      |  SI
`enforceWithoutIn`   | NO      |  *NO*
`assertWithoutIn`    | NO      |  SI

```
import std.stdio;
int main(string[] args) {
   
   writeln(enforceInsideIn(-5));
   writeln(assertInsideIn(-6));
   writeln(assertWithoutIn(-7));
   // questo fallisce
   // writeln(enforceWithoutIn(-8));
   
   return 0;
}

import std.exception;
int enforceInsideIn(int x) 
   in {
      enforce(x > 0);
   } body {
      return ++x;
   }


int assertInsideIn(int x) 
   in {
      assert(x > 0);
   } body {
      return ++x;
   }

int enforceWithoutIn(int x)  {
   enforce(x > 0);
   return ++x;
}

int assertWithoutIn(int x)  {
   assert(x > 0);
   return ++x;
}
```
