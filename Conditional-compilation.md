Verifica delle condizioni  che sono valutabili solo a compile-time, ad esempio:

* blocchi unittest: compilati solo se e' abilitato lo switch `-unittest`
* blocchi _in_ e _out_: non compilati sono se e' abilitato `-release`

Queste opzioni sono caratteristiche del D
* debug
* version
* static if
* is expression

## debug
Espressioni e dichiarazioni marcate con `debug` sono compilare se e' presente lo switch `-debug` (da non confondere con lo switch `-g` che indica al compilatore di aggiungere le informazioni simboliche di debug)

## static if
E' l'equivalente a compile-time di _if_ e determina se un pezzo di codice deve essere inserito o no.
L'espressione logica **deve** essere valutabile a compile-time

# Risorse
* [Tutorial di Ali Cehreli] (http://ddili.org/ders/d.en/cond_comp.html)
* TDPL pag. 
* D Cookbook cap. 4 pag. 84
* D Cookbook cap. 7 pag. 167
