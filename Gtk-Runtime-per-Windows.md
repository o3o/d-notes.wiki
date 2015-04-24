E' scaricabile da diversi siti:
# Versioni ufficiali 3.8.1
* [dal sito gtkD (come sourceforge)](http://gtkd.org/download.html)
* [sourceforge GTK+ 3.8.1](http://sourceforge.net/projects/gtkd-packages/files/gtk3-runtime/)

# Versioni precedenti
* [Sito GTK+ 3.6.4 32 bit](http://www.gtk.org/download/win32.php)
* [Sito GTK+ 3.6.4 64 bit](http://www.gtk.org/download/win64.php)
* [tarniko GTK+ 3.6.4](http://www.tarnyko.net/dl/)

# Versioni successive
* [sourceforge GTK+ 3.10.6](http://sourceforge.net/projects/gtkd-packages/files/gtk3-runtime/)
* [Gnome 32bit] (http://win32builder.gnome.org/) Questa versione ha problemi nella visualizzazione immagini.

# Problemi
## Errore con HeaderBar
E' descritto in [Vala list](https://mail.gnome.org/archives/vala-list/2014-January/msg00047.html) e accade in Win7 32 bit: se una applicazione ha un oggetto HeaderBar si genera un errore.
Si risolve installando la [versione di debug](http://win32builder.gnome.org/gtk+-bundle_CONTINUOUS_DEBUG-20131211_win32.zip). 
Comunque la X sul lato destro e' visualizzata male (come icona mancante)


La versione gtkD 2.4.2 ( [come descritto nel sito](http://gtkd.org/download.html)) utilizza  gtk+ 3.8.1,   quindi contiene il bug sulle HeaderBar sopra descritto.
