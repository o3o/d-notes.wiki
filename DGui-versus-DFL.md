[dgui](https://bitbucket.org/dgui) e' sviluppata da Antonio Davide Trogu e mantenuta da Denis Shelomovskij.
[dfl](https://github.com/rahim14/DFL) e' una libreria piu' vecchia creata inizialmente da Christopher E. Miller e con 16 forks in GitHub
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



# Riferimenti
* [DFL is really cool,Who can contact Christopher E. Miller?](http://forum.dlang.org/post/mhwrwanwhdzpkxllrdgb@forum.dlang.org)
* [DGui](http://forum.dlang.org/post/ljsvtcmguhmjhyottlnw@forum.dlang.org)