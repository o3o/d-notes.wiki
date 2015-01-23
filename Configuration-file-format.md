# SDL
## SDLang-D
[Libreria SDL] (Simple Declarative Language) per D. Dipende da [libInputVisitor](https://github.com/Abscissa/libInputVisitor)
### Pros
* Anche in C#
* Array
* Conversione di dati

### Cons
* Dipendenze
* Problemi di compilazione

# Yaml
## D-Yaml
[YAML parser](https://github.com/kiith-sa/D-YAML) per D.
Dipende da [tinyendian](https://github.com/kiith-sa/tinyendian).

# Ini
## ctini
[Libreria](https://github.com/krendil/ctini) per file ini.
Dipende da [pegged](https://github.com/PhilippeSigaud/Pegged). 

## ini.d
E' la [conversione in github](https://github.com/JesseKPhillips/ini.d) (un solo file) di un [progetto in DProgramming](http://www.dprogramming.com/ini.php) sviluppato da Christopher Miller.
### Pros
* Nessuna dipendenza
### Cons
* Nessun tests
* No package.d
* No DUB
* Ritorna i valori solo come stringa

## Dini
[Libreria](https://github.com/robik/DIni) per file ini.
L'[autore](https://github.com/robik) e' lo stesso di [pack-d](https://github.com/robik/pack-d).
Il codice e' abbastanza semplice
```
 // Parse file
  auto ini = Ini.Parse("path/to/file.conf");
  // Print foo.name1 value
  writeln(ini["foo"].getKey("name1"))
```
### Pros
* Nessuna dipendenza

### Cons
* Nessun tests
* Ritorna i valori solo come stringa


## inifiled
[Libreria](https://github.com/burner/inifiled) per file ini.
Usando degli attibuti pemettere  di serializzare e deserializzare direttamente le strutture su file ini.
## Baussini
[baussini](https://github.com/BaussProjects/baussini)

# Altro
## Toml
[Libreria](https://github.com/iccodegr/toml.d) per toml.
Dipende da [pegged](https://github.com/PhilippeSigaud/Pegged). 
### Pros
* Array
* Conversione di dati
### Cons
* Dipendenze
* Poco diffuso
* Nessun tests
* Piu' files
* No package.d

## onyx
[Libreria](https://github.com/onyx-itdevelopment/onyx-config) con un formato strano.

# References
* [forum](http://forum.dlang.org/post/lhbjmpfdxevthlgtgaoo@forum.dlang.org)