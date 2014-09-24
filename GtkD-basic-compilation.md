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

# Make
E' necessario prima scaricare e compilare gtkD
```bash
$ git clone https://github.com/gtkd-developers/GtkD.git
$ cd GtkD
$ make
```

una volta compilato si puo' includere la libreria libgtkd-2.a e passare al linker la libreria libdl mediante l'opzione `-L-ldl`. Inoltre si deve indicare dove sono i sorgenti di GtkD mediante l'opzione `-I`

Il comando e' del tipo:
```bash
$ dmd *.d /home/o3o/d/GtkD/libgtkd-2.a -I/home/o3o/d/GtkD/src -L-ldl -ofbin/hello
```

mentre nel makefile si deve indicare

```makefile
## libreria da includere
LIB += $(D_DIR)/GtkD/libgtkd-2.a
## percorso dei sorgenti
INCLUDES += -I$(D_DIR)/GtkD/src
## opzioni per il linker
LDFLAGS = -L-ldl
```


