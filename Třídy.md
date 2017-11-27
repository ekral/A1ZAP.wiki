Vyzkoušete si následující příklady naprogramovat sami a ověřte vaše řešení se vzorovým řešením.

### **Vytvořte třídu pro kruh**
Třída bude mít *poloměr*,*parametrický konstruktor s poloměrem* a metody, které vrátí *obvod* a *obsah*. Dále vytvořte ukázkový kód použití třídy kruh:
- definujte proměnnou *k1* typu *Kruh*
- vytvořte kód který vypíše obsah a obvod proměnné kruhu *k1*
- definujte proměnnou *o2* typu Kruh a kód, který porovná, zda má kruh *k1* stejný poloměr jako kruh *k2*.

1. Varianta **Bez zapouzdření**, poloměr je *public field*
    ```c#
    class Kruh
    {
        public double polomer;

        public Kruh(double delkaStrany)
        {
            this.polomer = delkaStrany;
        }

        public double Obvod()
        {
            double obvod = 2.0 * Math.PI * polomer;
            return obvod;
        }

        public double Obsah()
        {
            double obsah = Math.PI * polomer * polomer;
            return obsah;
        }
    }
    ```
    Použití
    ```c#
    static void Main(string[] args)
    {
        Kruh k1 = new Kruh(2);
        double obvod = k1.Obvod();            
        double obsah = k1.Obsah();
        Console.WriteLine($"Kruh ma polomer {k1.polomer}, obvod {obvod} a obsah {obsah}");   

        Kruh k2 = new Kruh(2);

        if(k1.polomer == k2.polomer)
        {
            Console.WriteLine("kruh k1 a k2 ma stejny polomer");
        }  
    }
    ```

### **Vytvořte třídu pro výpočet splátky [úroku](http://www.aristoteles.cz/matematika/financni_matematika/hypoteka-vypocet.php)** 
Následující řešení je zjednodušené a chybí v něm zapouzdření a možná optimalizace.

- Definice třídy

    ```c#
    class Hypoteka
    {
        public int pocetLetSplaceni = 20;
        public double rocniUrokProcenta = 2;
        public double dluh = 1000000;

        public double VratSplatku()
        {
            int n = pocetLetSplaceni * 12; // pocet mesicu splaceni
            double i = rocniUrokProcenta / (12 * 100); // desetinne cislo

            double v = 1 / (1 + i);
            double splatka = (i * dluh) / (1 - Math.Pow(v, n));

            return splatka;
        }

        public double VratCelkovouCastku()
        {
            double splatka = VratSplatku();
            double castka = splatka * pocetLetSplaceni * 12;

            return castka;
        }
        public Hypoteka(int pocetLetSplaceni, double rocniUrokProcenta, double dluh)
        {
            this.pocetLetSplaceni = pocetLetSplaceni;
            this.rocniUrokProcenta = rocniUrokProcenta;
            this.dluh = dluh;
        }
    }
    ```
- Použití
    ```c#
    static void Main(string[] args)
    {
        Hypoteka hypoteka = new Hypoteka(10, 2, 1000000);
        double splatka = hypoteka.VratSplatku();

        Console.WriteLine($"Kdyz si pujcis {hypoteka.dluh} Kc na {hypoteka.pocetLetSplaceni} let");
        Console.WriteLine($"tak budes mesicne platit {hypoteka.VratSplatku():F2} Kc");
        Console.WriteLine($"Celkem zaplatis {hypoteka.VratCelkovouCastku():F2}");
    }
    ```