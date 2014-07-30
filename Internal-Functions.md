I dont know if those functions are userful for anyone, if you want, you can use then.

The main reason for explaining then is to avoid the really rare cases when you try to create a function with the same name.

### Started with underline

As Python convencion, a internal funcion/method is started with underline to declare that this method/function is private. So, i've adopted the same principle here.

As any other cprint function, the internal functions also start with c, but, with a underline before, so, all internal functions start with **_c**.

### _cmarkup function

This internal function is responsable for convert the [tags](https://github.com/drhoome/cprint/wiki/tags)/markup language to POSIX escape characters.

### _cbackg function

This internal fucntion is responsable for adding background to the text.

### Information

* Theres other internal code, but, it isnt inside a function
* Theres no internal or external variable inside the global scope, only local function variables.