Vyzkoušejte si následující příklady naprogramovat sami a ověřte vaše řešení se vzorovým řešením. Nejprve je lepší odladit program bez vstupu od uživatele a teprve poté dodělat vstup například z konzole. 

- Výpočet splátky [uroku](http://www.aristoteles.cz/matematika/financni_matematika/hypoteka-vypocet.php)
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