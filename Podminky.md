Vyzkoušete si následující příklady naprogramovat sami a ověřte vaše řešení se vzorovým řešením.

## Maximum/minimum ze dvou čísel
Pomocí podmíněného příkazu *if* otestujte a vypište hodnotu větší proměnné ze dvou.
  - Pomocí booleanovského výrazu ```a > b``` který vrátí *true* pokud je *a* větší než *b* a jinak vrátí false otestujeme, která z proměnných je větší. Tento výraz potom použijeme v podmíněném příkazu ```if(a > b)```, kdy pokud bude výraz pravdivý, tak vypíšeme na konzoli hodnotu proměnné *a* příkazem  ```Console.WriteLine(a);``` a když výraz nebude pravdivý tak použijeme klíčové slovo ```else``` a vypíšeme hodnotu proměnné *b*.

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
   
