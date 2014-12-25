# Introduzione
## Observer pattern 
Il seguito e' tratto da [observer-pattern](http://www.oodesign.com/observer-pattern.html)

### Motivazione
Non possiamo parlare di Object Oriented Programming senza considerare lo stato
degli oggetti. Dopo tutto la programmazione orientata agli oggetti riguarda gli
oggetti e la loro interazione . I casi in cui alcuni oggetti devono essere
informati sui cambiamenti intercorsi in altri oggetti sono frequenti. 
Avere un buon design significa disaccoppiare il più possibile e ridurre le
dipendenze. Il pattern Observer può essere utilizzato ogni volta che un
soggetto deve essere osservato da uno o più osservatori.

Supponiamo di un gestore di scorte, che fornisce i dati per diversi tipi di
client. Vogliamo avere un client implementato come un'applicazione web based ,
ma in un prossimo futuro abbiamo bisogno di aggiungere client per i dispositivi
mobili, Palm o Pocket PC, o di avere un sistema di notifica agli utenti con
avvisi sms. Ora è semplice vedere a cosa serve il pattern
Observer: dobbiamo separare il soggetto (server delle scorte) dai suoi
osservatori (applicazioni client) in modo tale che l'aggiunta di nuovo
osservatore sarà trasparente per il server.

### Intento
Definisce una dipendenza uno-a -molti fra oggetti in modo che quando un oggetto cambia stato , tutti i dipendenti sono stati notificati e aggiornati automaticamente.

##Signal and slot
Signal e slot sono implementazioni del pattern Observer: 
l'emissione di  un segnale provoca la chiamata di tutti gli observers connessi.

Un *segnale* e' un evento osservabile, o almeno la notifica che l'evento e' accaduto.
Uno -slot* è un potenziale osservatore, solitamente nella forma di una funzione da chiamare.
Si connette un segnale di uno slot per stabilire il rapporto osservabile-osservatore.

Qualcosa emette un segnale quando l'evento pubblicizzato o variazione di stato
accade. 
Cioe' l' "emitter" deve richiamare tutte le funzioni (slot) che hanno
registrato un interesse (connettendosi) a questo evento (segnale).

# Implementazioni 
Ci sono diverse implementazioni in D dei Signal-slot
* [events](https://github.com/bithavoc/events.d)
* [Orvid event](https://github.com/Orvid/std.event)
* [heapsource event](https://github.com/heapsource/events.d)
* [pubsub](https://github.com/PaulFreund/pubsub.d)

## std.signal
E' la versione ufficiale, probabilmente presa da [phobosX](https://github.com/phobos-x).

Implementa il pattern observer fornendo un mixin da inserire nel soggetto
(cioe' colui che genera l'evento). Grazie al mixin il subject acquista i metodi
_connect_ e _disconnect_ che permettono agli observer di registrarsi, e il
metodo _emit_ con cui il soggetto puo' notificare l'evento.

Al mixin si deve passare la firma dello slot, cioe' quali sono gli argomenti
che la funzione deve avere per essere passata a connect

## orvid
A .net inspired event framework for D

# Riferimenti 
* [Pagina dlang std.signal](http://dlang.org/phobos/std_signals.html)
* [A Deeper Look at Signals and Slots](http://www.elpauer.org/2008/05/a-deeper-look-at-signals-and-slots/)
* [Pattern observer](http://www.dofactory.com/Patterns/PatternObserver.aspx)
