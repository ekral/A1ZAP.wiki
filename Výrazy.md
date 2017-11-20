Vyzkoušejte si následující příklady naprogramovat sami a ověřte vaše řešení se vzorovým řešením. Nejprve je lepší odladit program bez vstupu od uživatele a teprve poté dodělat vstup například z konzole. 

- Spočítejte obvod a obsah následujících obrazců:
  - **Čtverec** Nejprve definujeme proměnnou typu *double*, tedy desetinné číslo, s názvem *delkaStrany* a poté definujeme proměnné *obvod* a *obsah*, opět typu *double*, kterým hned při inicializaci přiřadíme hodnoty pomocí výrazů pro výpočet obvodu a obsahu.
    ```c#
    double delkaStrany = 5;
    double obvod = 2 * delkaStrany;
    double obsah = delkaStrany * delkaStrany;
    ```
  - **Obdélník** Postupujeme stejně jako u čtverce, ale tentokrát máme rozměry definované pomocí dvou proměnných *delka* a *sirka*.
    ```c#
    double sirka = 2;
    double delka = 3;
    
    double obvod = delka + sirka;
    double obsah = delka * sirka;
    ```
- Výpočet [splátky úroku](http://www.aristoteles.cz/matematika/financni_matematika/hypoteka-vypocet.php)
    ```c#
    int pocetLetSplaceni = 20;
    double rocniUrokProcenta = 2;
    double D = 1000000; // dluh

    int n = pocetLetSplaceni * 12; // pocet mesicu splaceni
    double i = rocniUrokProcenta / (12 * 100); // desetinne cislo

    double v = 1 / (1 + i);
    double splatka = (i * D) / (1 - Math.Pow(v, n));

    Console.WriteLine($"Kdyz si pujcis {D} Kc a budes je splacet {pocetLetSplaceni} let, tak kazdy mesic budes platit {splatka:F2} Kc");
    ```