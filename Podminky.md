Vyzkoušete si následující příklady naprogramovat sami a ověřte vaše řešení se vzorovým řešením.

## Větší ze dvou čísel
Pomocí podmíněného příkazu *if* otestujte a vypište hodnotu větší proměnné ze dvou.
* Pomocí booleanovského výrazu ```a > b``` který vrátí *true* pokud je *a* větší než *b* a jinak vrátí false otestujeme, která z proměnných je větší. Tento výraz potom použijeme v podmíněném příkazu ```if(a > b)```, kdy pokud bude výraz pravdivý, tak vypíšeme na konzoli hodnotu proměnné *a* příkazem  ```Console.WriteLine(a);``` a když výraz nebude pravdivý tak použijeme klíčové slovo ```else``` a vypíšeme hodnotu proměnné *b*.

    ```c#
    double a = 3;
    double b = 2;

    if(a > b)
    {
        Console.WriteLine(a);
    }
    else
    {
        Console.WriteLine(b);
    }
    ```

## Modulo
To zda je číslo dělitelné bezezbytku jiným číslem můžeme zjistit pomocí modulo operátoru, což který vrací zbytek po celočíselném dělení, například výraz ``` 8 % 3```, vrátí číslo 2, protože číslo 3 se vejde do čísla 8 beze zbytku dvakrát a *8 - (3 * 2)* je *2*.

* **Sudé číslo** Pomocí operátoru modulo ```x % 2 == 0``` otestujeme, zda je číslo sudé, tedy že číslo je bezezbytku dělitelné dvěma (zbytek po dělení dvěma je nulový).

    ```c#
    int x = 8;
    if(x % 2 == 0)
    {
        System.Console.WriteLine("sude");
    }
    ```
   
* **Líché číslo** Postupujeme stejně jako u sudého čísla, jen zbytek po dělení dvěma musí být roven *1*, výraz v podmínce tedy budeo ```x % 2 == 1```.

    ```c#
    int x = 7;
    if(x % 2 == 1)
    {
        System.Console.WriteLine("liche");
    }
    ```
