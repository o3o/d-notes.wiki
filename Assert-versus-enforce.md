## Dal [forum](http://forum.dlang.org/thread/omihpnzcfvkgvlviwmkf@forum.dlang.org)
Assert is for things that is completely controlled by your 
program. If an assert fails, it is something you, the programmer, 
can fix by changing the code.

enforce is for things that interact with the outside world at 
runtime. It might be fixable by the user, creating a file or 
something like that.

Asserts are removed in release builds, enforces remain.

Asserts are used to verify internal sanity of application and 
never happen if it does not contain programming errors.

Enforces provide syntax sugar for routine error handling under 
normal workflow.


## Da TDPL
E' un peccato che `assert` sparisca nelle release build, perche' il suo uso e'
molto conveniente.

Invece di scrivere:

    if (!expr1) throw new SomeException;
      ...
    if (!expr2) throw new SomeException;
    ...
    if (!expr3) throw new SomeException;

si puo' scrivere

    assert(expr1);
    ...
    assert(expr2);
    ...
    assert(expr3);

Dato che `assert` è così conciso, molte librerie offrono una funzionalita'
"always assert" che controlla una condizione e genera un'eccezione se la
condizione è zero, indipendentemente se si compila in modalità *release* o
meno.

Tali controlli hanno in C++  nomi come VERIFY, ASSERT_ALWAYS, or ENFORCE.

D definisce una tale funzione in `std.exception` con il nome *enforce*.
*Enforce* si usa con la stessa sintassi *assert*:

    enforce(expr1);
    enforce(expr2, "That isn’t quite true");

Se espressione passata è zero, *enforce* genera un oggetto di tipo Exception 
inpendentemente dal fatto che si è compilato il programma in modalità
non-release o release . Se si vuole generare un tipo diverso, è possibile
specificarlo come segue:

    import std.contracts;
    bool something = true;
    enforce(something, new Error("Something isn’t right"));

Se *something* è zero, il secondo argomento è generato, *enforce* lo valuta
pigramente in modo tale che nessuna creazione di oggetti si verifica se espr1 è diverso da zero.

Anche se `assert` e `enforce` appaiono molto simili, hanno fondamentalmente diversi.
Non dimenticare le differenze tra i due:

* `assert` controlla la logica dell'applicazione, mentre `enforce` controlla
  condizioni di errore che non minacciano l'integrità della vostra applicazione

* `assert` genera solo l'eccezione irreversibile `AssertError`, mentre `enforce`
  genera per impostazione predefinita un'eccezione recuperabile (e può generare
  qualsiasi eccezione con un argomento extra) .

* `assert` può scomparire, quindi non prenderlo in considerazione quando
  analizzate il flusso della funzione; *enforce* non scompare mai, così dopo
  aver chiamato `enforce(x)` potete assumere  che *c* sia diverso da zero.
