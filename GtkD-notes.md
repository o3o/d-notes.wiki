# Compilazione di progetti con gtkD
Vi sono due possibilita' per compilare un progetto con Gtk (come del resto per ogni altro progetto)
* Usare Dub
* Usare make

## Dub
Basta aggiungere
```json
"dependencies": {
    "gtk-d:gtkd": ">=2.4.0"
}
```

## Make in Linux
E' necessario prima scaricare e compilare gtkD. Con make

```bash
$ git clone https://github.com/gtkd-developers/GtkD.git
$ cd GtkD
$ make gtkd
```
mentre con [dub](https://github.com/gtkd-developers/GtkD/issues/76):
```
$ dub build gtk-d:gtkd
```
una volta compilato si puo' includere la libreria libgtkd-2.a e passare al linker la libreria libdl mediante l'opzione `-L-ldl`. 

Inoltre si deve indicare dove sono i sorgenti di GtkD mediante l'opzione `-I`

Il comando e' del tipo:
```bash
$ dmd *.d /home/o3o/d/GtkD/libgtkd-2.a 
  -I/home/o3o/d/GtkD/src 
  -L-ldl 
  -ofbin/hello
```

Nel makefile si deve quindi indicare

```makefile
## libreria da includere
LIB += $(D_DIR)/GtkD/libgtkd-2.a
## percorso dei sorgenti
INCLUDES += -I$(D_DIR)/GtkD/src
## opzioni per il linker
LDFLAGS = -L-ldl
```

## Make in Windows
TO Do

# Problemi con Windows
## Prompt di DOS
All'avvio compare sempre sullo sfondo il prompt di dos.
Dal [forum](http://forum.dlang.org/post/orqbdfkqmoeahgcoztkj@forum.dlang.org)
> Questo avviene  perché in windows si dovrebbe dire che al linker che l'eseguibile dovrebbe appartenere al sottosistema Windows. 
> Normalmente si devono specificare le opzioni appropriate optlink

La soluzione e':
> Pass the following argument to dmd
> ```
> $ dmd.exe -L/SUBSYSTEM:WINDOWS gtkd_app.d
> ```

La procedura, con riferimento a mingwin, e' descritta anche [in stackoverflow](http://stackoverflow.com/questions/2281514/how-to-hide-command-prompt-for-my-windows-gtk-apps) 

In dub si puo' usare per 32bit (vedi ad esempio [dtk](https://github.com/AndrejMitrovic/dtk/blob/master/dub.json):
```json
 "dflags-windows-x86": ["-L/SUBSYSTEM:WINDOWS:5.01"],
```
e per il 64bit:
```json
 "dflags-windows-x86_64": ["-L/SUBSYSTEM:WINDOWS:5.02"],
```
### Riferimenti
* [How to disable the DOS window at the start of my program on D](http://forum.dlang.org/post/oyzeygslxcxayagmgmba@forum.dlang.org)
* [Hide console of gui program coded by gtkD](http://forum.dlang.org/post/xkvdpdsfzevanucrgkud@forum.dlang.org)

## Errore con HeaderBar
E' descritto in [Vala list](https://mail.gnome.org/archives/vala-list/2014-January/msg00047.html) e accade in Win7 32 bit: se una applicazione ha un oggetto HeaderBar si generara un errore.
Si risolve installando la [versione di debug](http://win32builder.gnome.org/gtk+-bundle_CONTINUOUS_DEBUG-20131211_win32.zip). 
Comunque la X sul lato destro e' visualizzata male (come icona mancante)

# Installazione del runtime 32bit
Come descritto  nelle [note a Win32](Win32 notes), vi sono diversi posti da cui scaricare il runtime. 
Il sito ufficiale di GTK+ contiene ancora la versione 3.6, il sito di GtkD contiene la versione 3.10 con il bug sulle HeaderBar.
L'installazione piu' aggiornata e' quella di [Gnome 32bit] (http://win32builder.gnome.org/). 
Basta scompattare da qualche parte (es `c:\gtk3`) e quindi aggiungere il percorso al path come descritto [qui](http://www.gtk.org/download/win32_tutorial.php)

# Riferimenti
* [Win32 notes](Win32 notes)
* [Win64 Notes](Win64 Notes)
