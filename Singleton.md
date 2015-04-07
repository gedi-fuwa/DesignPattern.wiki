Hier die Beschreibung des Singleton Patterns mit Codebeispiel.

---
Singelton ist ein Entwurfsmuster das dafür sorgt, dass es nur eine Instanz einer
Klasse gibt. Diese ist global zugreifbar und durch den privaten Konstruktor wird
verhindert, dass andere Klassen Instanzen erstellen können.

Die Klasse Singelton besteht so aus einem privaten Konstruktor,
Kopierkonstruktor, einem Zeiger auf die einzigartige Instanz und natürlich dem
Destruktor. Nur eine Methode ist öffentlich, die "GetInstanz"-Methode.

Es gibt viele verschiedene Versionen des Musters. Wir haben uns für diese
Variante entschieden. Hier muss man zwischen zwei Versionen unterscheiden. es
gibt eine Eager und eine Lazy Version.

Bei der Eager Loading Version findet das erzeugen der Instanz beim laden der
Klasse statt. Vorteile sind hier die Einfachheit und die Threadsicherheit.
Jedoch gibt es auch Nachteile. Durch eine verfrühte Erzeugung können Probleme
entstehen. Wenn vor der Initialisierung Informationen benötigt werden kann es zu
Problemen kommen. Auch eine zu frühe Erzeugung bei ressourcenintensiven
Singelton kann Probleme machen.

Man sieht der Eager Loding ist nur sinnvoll, wenn es sich um kleine Singeltons
handelt.

Anderst funktioniert das Lazy Loading. Hier wird die Instanz erst beim ersten
Aufruf erzeugt. Die Methode GetInstance überprüft ob bereits eine Instanz
erzeugt wurde und erstellt für den Fall das es keine gibt, eine neue. Fals es
bereits eine Instanz gibt wird diese zurück gegeben.

Problem bei dieser Methode ist die Threadsicherheit. Diese ist nicht mehr
gegeben. Ein Beispiel für einen Singelton von Scott Meyers, bei dem auch das
Objekt beim Ende des Programms zerstört wird: 

    class Singleton
    {
    private:
        // Standard- und Copykonstruktor sind private. 
        // Nur Methoden dieser Klasse können auf sie 
        // zugreifen.
        Singleton() {};
        Singleton(const Singleton&);
    
        // Es gibt nur eine Instanz. Jede Zuweisung wäre
        // eine Selbstzuweisung.
        // Da Selbstzuweisungen selten Sinn machen, ist
        // der op= privat
        Singleton& operator=(const Singleton&);
    public:
        // Diese statische Methode erzeugt die einzige
        // Instanz.
        // Nur über diese Methode erhalten Anwender den 
        // Zugriff auf die Instanz.
        static Singleton& GetInstanz() 
        {
            // Die Instanz wird erst beim ersten Aufruf
            // erzeugt.
            // Endet das Programm, wird Instanz vernichtet.
            static Singleton Instanz;
            return Instanz;
        }
    };

Natürlich kann man sich auch für eine andere Art von Singelton entscheiden,
jedoch ist dies eine einfache Art Singelton umzusetzen. 