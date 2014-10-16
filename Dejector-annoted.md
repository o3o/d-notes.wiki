## Definizioni
### _d_newclass
E' un [runtime hook](http://wiki.dlang.org/Runtime_Hooks). Sono delle funzioni che il compilatore puo' chiamare automaticamente in determinate circostanze.

`_d_newclass` e' fatta cosi':
```
Object _d_newclass(const ClassInfo ci)
```

dove `ClassInfo` e' un alias per `TypeInfo_Class`:
```
alias TypeInfo_Class ClassInfo;
```

`TypeInfo_Class` e'
> Runtime type information about a class. Can be retrieved from an object instance by using the .classinfo property. 

Il compito di e' allocare la memoria per l;oggetto e porlo nello stato iniale come descritto [qui](https://www.mail-archive.com/digitalmars-d@puremagic.com/msg86557.html)
> All _d_newclass does is allocate memory for the object and initialize it to it's initial state (i.e. if an int member is initialized to 5, it does this). It does not call the constructor. So no, I was assuming you'd either re-use it, or implement some other allocation means.
....
```
class C {
    int x;
    this(int x){this.x = x;}
}
void main() {
    C c = cast(C)_d_newclass(typeid(C));
    c.__ctor(1);
    writeln(c.x); // outputs 1
}
```

### Traits
[Traits](http://dlang.org/traits.html) sono estensioni al linguaggio per permettere ai programmi, in fase di compilazione, di ottenere informazioni interne al compilatore. 
Sono note anche come _compile time reflection_. 

Queste estensioni sono definite con una sintassi speciale facilmente estendibile (simile a Pragma) in modo che nuove funzionalità possono essere aggiunti secondo necessità.

I traits usati da dejector sono in [std.traits](http://dlang.org/phobos/std_traits.html): 
`std.traits` contiene dei templates con cui estrarre informazioni sui tipi a _compile time_.

I template usati sono:
#### fullyQualifiedName
Ritorna il nome completo di un tipo o di un simbolo. Si può pensare come convertitore intelligente da tipo/simbolo a stringa.
```
module mymodule;
import std.traits;
struct MyStruct {}
static assert(fullyQualifiedName!(const MyStruct[]) == "const(mymodule.MyStruct[])");
static assert(fullyQualifiedName!fullyQualifiedName == "std.traits.fullyQualifiedName");
```
#### moduleName

Ritorna il nome del modulo (compreso il package) del simbolo dato.
```
import std.traits;
static assert(moduleName!moduleName == "std.traits");
```
#### hasMember(T, string name)
Ritorna `true` se e solo se `T` è un aggregato che definisce un simbolo chiamato `name`.
Ad esempio:
```
hasMember!(T, "__ctor")
```
ritorna `true` se  `T` ha un costruttore.


#### ParameterTypeTuple(func...) if (func.length == 1 && isCallable!func)
Ritorna, come una tupla, i tipi dei parametri di una funzione, di un puntatore a funzione, di un delegato, di una struttura con un opCall, di un puntatore ad una struct con un opCall, o di una classe con un opCall.

## Oggetti usati
### Interfaccia Scope
Ha un solo metodo:
```
Object get(string key, Provider provider)
```

Ha la responsabilita' di generare un oggetto con chiave passata. La generazione e' sempre delegata a `Provider` e ciascuna realizzazione dell'interfaccia definisce una modalita' diversa di creazione.
In particolare: 
* `NoScope` ritorna direttamente l'oggetto creato dal `Provider`
* `Singleton` se l'oggetto con chiave passata non esiste, lo crea con il `Provider`, altrimenti ritorna quello gia' creato.

### Interfaccia Provider
Ha un solo metodo:
```
Object get();
```
La sua finalita' e' generare un istanza di una interfaccia. 

Vi sono tre reallizzazioni:
* ClassProvider(T)
* FunctionProvider
* InstanceProvider
La piu' complessa e' `ClassProvider`, le altre due si limitano a resituire l'oggetto passato nel costruttore (InstanceProvider) oppure chiamare un delegate sempre passata al costruttore (FunctionProvider)

Il lavoro sporco in `ClassProvider` e' fatto falla funzione `generateGet` che ritorna una stringa passata ad `mixin`
Ad esempio, se
```
module mymodule
class Foo {}
class Bar {
   this(Foo foo) {}
}
```
`generateGet!Foo` genera:

```
Object get() {
   auto instance = cast(T) _d_newclass(T.classinfo);
   return instance; 
}
```
`generateGet!Bar` genera:
```
Object get() {
   auto instance = cast(T) _d_newclass(T.classinfo);
   import mymodule;
   instance.__ctor(this.dej.get!(Foo));
   return instance; 
}
`dej` e' una istanza di `dejector` passata al costruttore di `ClassInstance`

```


### Struttura Binding
Struttura che raccoglie la chiave, lo scope e il provider

### Classe dejector

## Riferimenti
* [What happens when I call new (SO)](http://stackoverflow.com/questions/23873524/what-happens-when-i-call-new/23874589#23874589)