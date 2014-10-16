# Definizioni
## _d_newclass
E' un [runtime hook](http://wiki.dlang.org/Runtime_Hooks). Sono delle funzioni che il compilatore puo' chaimare automaticamente in determinate circostanze.

`_d_newclass` e' fatta cosi':
```
Object _d_newclass(const ClassInfo ci)
```

dove ClassInfo e' un alias
```
alias TypeInfo_Class ClassInfo;
```
e `TypeInfo_Class` e'
> Runtime type information about a class. Can be retrieved from an object instance by using the .classinfo property. 

## Traits
[Traits](http://dlang.org/traits.html) sono estensioni al linguaggio per permettere ai programmi, in fase di compilazione, di ottenere informazioni interne al compilatore. Sono note  anche come _compile time reflection_. 
Queste estensioni sono definite con una sintassi speciale facilmente estendibile (simile a Pragma) in modo che nuove funzionalità possono essere aggiunti secondo necessità.

I traits usati da dejector sono in [std.traits](http://dlang.org/phobos/std_traits.html): templates con cui estrarre informazioni sui tipi a _compile time_
Sono usati
### fullyQualifiedName
Ritorna il nome completo di un tipo o di un simbolo. Si può pensare come convertitore intelligente da tipo/simbolo a stringa.
```
module mymodule;
import std.traits;
struct MyStruct {}
static assert(fullyQualifiedName!(const MyStruct[]) == "const(mymodule.MyStruct[])");
static assert(fullyQualifiedName!fullyQualifiedName == "std.traits.fullyQualifiedName");
```
### moduleName

Ritorna il nome del modulo (compreso il package) del simbolo dato.
```
import std.traits;
static assert(moduleName!moduleName == "std.traits");
```
### hasMember(T, string name)
Ritorna `true` se e solo se `T` è un aggregato che definisce un simbolo chiamato `name`.
Ad esempio:
```
hasMember!(T, "__ctor")
```
ritorna `true` se  `T` ha un costruttore.


### ParameterTypeTuple(func...) if (func.length == 1 && isCallable!func)
Ritorna, come una tupla, i tipi dei parametri di una funzione, di un puntatore a funzione, di un delegato, di una struttura con un opCall, di un puntatore ad una struct con un opCall, o di una classe con un opCall.

# Riferimenti
* [What happens when I call new (SO)](http://stackoverflow.com/questions/23873524/what-happens-when-i-call-new/23874589#23874589)