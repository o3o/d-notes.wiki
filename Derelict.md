# Nomenclatura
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
# Dynamic Bindings and Static Bindings
(tradotto da [Dynamic Bindings and Static Bindings](http://derelictorg.github.io/dynstat.html))

Il binding in Derelict e' `dynamic`.

## Terminologia

**binding**  un'interfaccia per una libreria in un linguaggio che permette alla libreria di essere utilizzata in un'altro linguaggio. Tipicamente, il *binding* fornisce una mappatura uno-a-uno all'interfaccia originale. 
Per esempio, tutti i tipi e le funzioni dichiarate nei pacchetti Derelict corrispondono esattamente ai tipi e le funzioni delle librerie C originarie, salvo nei casi in cui l'API originale utilizza un nome di variabile o un tipo che è una parola chiave in D.
Le associazioni sono a volte erroneamente indicato come **wrapper**

**wrapper**  un'interfaccia a alto livello per una libreria. I wrapper sono in genere scritte nello stesso linguaggio dell'API sottostante, o quello della libreria  originale o del binding  alla libreria. 
Per esempio, un wrapper per OpenGL scritto in D sarebbe da scrivere sopra ad un binding  a OpenGL. 
I wrapper in genere forniscono funzionalità che rendono l'utilizzo  della libreria più conveniente. 
Ad esempio, un wrapper in D per OpenGL  potrebbe utilizzare le classi per rappresentare  oggetti OpenGL come texture e shader, incapsulando funzioni comunemente raggruppate  in metodi di classe. 
Nessuno dei pacchetti in Derelict e' un wrapper, sono tutti binding. 

**static linking**  si verifica in fase di compilazione quando si costruisce un eseguibile con un linguaggio staticamente compilato come C, C ++ o D. 
Tutti i file oggetto generati dal compilatore vengono inviati al linker, che li unisce, insieme ad eventuali librerie statiche necessarie all' applicazione, al fine di generare l' eseguibile finale. 

La libreria statica è un archivio contenente i file oggetto precompilati che sono tutti combinati nell'eseguibile finale. 
Librerie statiche in Windows  hanno l'estensione del file `.lib`; librerie statiche sui sistemi POSIX hanno estensione `.a` estensioni. 
Dal momento che gli oggetti nella libreria statica diventano una parte del file eseguibile, aumentano le sue dimensioni. 
Quando le nuove versioni di una libreria statica sono rilasciati con correzioni di bug e miglioramenti, tutte le applicazioni che lo utilizzano devono essere ricompilati in modo che i nuovi oggetti possono diventare parte del file eseguibile .

**dynamic linking** come lo *static linking*, questo avviene solo dopo la fase di compilazione quando si costruisce un eseguibile con un linguaggio staticamente compilato come C, C++ o D. 
Tuttavia, invece di collegare con una `static library`, il linker collega  direttamente una *shared library* o, di solito su sistemi Windows, con una *import library* (che, confusamente, hanno l'estensione del file `.lib` come le librerie statiche). 

Le librerie condivise sono indicati in Windows come *dynamic link libraries*  (di solito con estensione `dll`) e come *shared objects* sulla maggior parte dei sistemi POSIX (con estensione `.so`). 

Se i nomi e i formati di file possono essere diversi, tutte le librerie condivise sono fondamentalmente le stesse. 

Come le librerie statiche, le *shared libraries* sono file di archivio contenenti oggetti precompilati. La differenza è che le librerie shared **non** sono combinate nell'eseguibile finale. 

Invece, linker inserisce delle informazioni che  sono usate dal sistema operativo all'avvio dell'applicazione per caricare la libreria condivisa in memoria.
Questo consente a una singola libreria di essere condivisa da più applicazioni, il che rende i file eseguibili più piccoli e consente a tutte le applicazioni che utilizzano la stessa libreria di beneficiare quando la libreria viene aggiornata con correzioni di bug o miglioramenti. 

Per contro  significa anche che la libreria condivisa deve essere disponibile sul sistema dell'utente finale nel percorso di ricerca delle librerie di sistema.

**dynamic loading** come *dynamic linking* utilizza le librerie condivise, ma non vi è alcun *fase di link step* dopo la compilazione. 
Invece, le librerie condivise vengono caricate manualmente dall'eseguibile in fase di esecuzione. 

Per essere chiari, il collegamento dinamico ha una dipendenza nella fase *link* (*link-time*) dalla libreria, quando l'eseguibile finale viene generato; il sistema operativo poi caricherà le pertinenti librerie condivise in fase di esecuzione

Il *dynamic loading* non invece  dipendenze nella fase di link e l'eseguibile può essere generato dal linker senza che siano presenti nel sistema le librerie condivise.

Affinche' il caricamento dinamico possa funzionare, il programma deve fare uso di API specifiche per il SO usato (o wrapper di terze parti) per caricare le librerie condivise nello spazio di memoria del processo e per assegnare i simboli della libreria a puntatori dichiarati per tale scopo.

In altre parole, la libreria condivisa viene caricata manualmente anziché automaticamente. 
La libreria condivisa deve essere comunque disponibile sul sistema dell'utente finale in una posizione che è nel percorso di ricerca della libreria di sistema. 

Oltre a eliminare le dipendenze link-time, un altro vantaggio di questo approccio è che consente a diverse implementazioni di interfaccia di una libreria condivisa di essere facilmente scambiati in fase di esecuzione.


# Compilare con make
Scaricare e compilare i componenti necessari, 
```
git clone https://github.com/DerelictOrg/DerelictUtil.git
dub build
```

quindi linkare in make 

```makefile
# DerelictUtil
# https://github.com/DerelictOrg/DerelictUtil
LIB += $(D_DIR)/DerelictUtil/lib/libDerelictUtil.a
DCFLAGS_IMPORT += -I$(D_DIR)/DerelictUtil/source
DCFLAGS_LINK += $(LINKERFLAG)-ldl

```
# Riferimenti
* [Pagina ufficiale](http://derelictorg.github.io/)
* [Wiki di DerelictUtil](https://github.com/DerelictOrg/DerelictUtil/wiki)

