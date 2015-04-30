# Compilazione con make
Gli strumenti necessari sono:
* [GNU make](http://gnuwin32.sourceforge.net/packages/make.htm)
* [Gtk runtime 32bit](Gtk Runtime per Windows)
* [GNU CoreUtils](http://www.gnu.org/software/coreutils/) (*opzionale*)

## Installazione di make
Il make di DigitalMars installato con D sembra avere dei problemi.
Quindi
* scaricare [GNU make](http://gnuwin32.sourceforge.net/packages/make.htm)
* installarlo ad es. in `c:\Program files\GnuWin32`
* rinominare `C:\D\dmd2\windows\bin\make.exe` in `C:\D\dmd2\windows\bin\make_dm.exe`

# Compilazione con dub
Se compare:
```
the application failed to initialize properly 0xc0150002
```

e' necessario installare *Visual C++ 2005 and 2008 redistributable*
* [Versione 2005](http://www.microsoft.com/en-us/download/details.aspx?id=5638)
* [Versione 2010](http://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=5555)

# Note
## Nascondere la console
In winXP all'avvio compare la console.

Dal [forum](http://forum.dlang.org/post/orqbdfkqmoeahgcoztkj@forum.dlang.org)
> Questo avviene  perché in windows si dovrebbe dire che al linker che l'eseguibile dovrebbe appartenere al sottosistema Windows. 
> Normalmente si devono specificare le opzioni appropriate optlink

La [soluzione](http://forum.dlang.org/post/oyzeygslxcxayagmgmba@forum.dlang.org) e':
> Pass the following argument to dmd
> ```
> $ dmd.exe -L/SUBSYSTEM:WINDOWS *.d
> ```

La procedura, con riferimento a mingwin, e' descritta anche [in stackoverflow](http://stackoverflow.com/questions/2281514/how-to-hide-command-prompt-for-my-windows-gtk-apps)

Per disabilitare in DUB vedere il [dub di DFL](https://github.com/rahim14/DFL/blob/master/example/dub.json)

# Riferimenti
* [How to disable the DOS window at the start of my program on D](http://forum.dlang.org/post/oyzeygslxcxayagmgmba@forum.dlang.org)
* [Hide console of gui program coded by gtkD](http://forum.dlang.org/post/xkvdpdsfzevanucrgkud@forum.dlang.org)