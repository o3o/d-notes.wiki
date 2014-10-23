[dgui](https://bitbucket.org/dgui) e' sviluppata da Antonio Davide Trogu e mantenuta da Denis Shelomovskij.

[dfl](https://github.com/rahim14/DFL) e' una libreria piu' vecchia creata inizialmente da [Christopher E. Miller](http://www.dprogramming.com/dfl.php)e con 16 forks in GitHub
# Eventi
## dgui
```D
btn.click.attach(&click);
...
private void click(Control sender, EventArgs e)	{ ..}
```
## dfl
```D
btn.click ~= &click;
...
private void click(Control sender, EventArgs e)	{ ..}
```

# Compilare i file di risorsa
Spiegato in
* [DWinProgramming](https://github.com/AndrejMitrovic/DWinProgramming)
* [Wiki](http://prowiki.org/wiki4d/wiki.cgi?D__Tutorial/WindowsResources)

# Riferimenti
* [DFL is really cool,Who can contact Christopher E. Miller?](http://forum.dlang.org/post/mhwrwanwhdzpkxllrdgb@forum.dlang.org)
* [DGui](http://forum.dlang.org/post/ljsvtcmguhmjhyottlnw@forum.dlang.org)