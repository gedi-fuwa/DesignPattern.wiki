Hier die Beschreibung des Observer Patterns mit Codebeispiel.
---
Das Observer Pattern gehört zur Kategorie der Verhaltensmuster der Entwurfsmuster. 
Bei diesem Muster geht es um die Bekanntmachung von Änderungen. Dazu arbeiten vier
Klassen zusammen.

Diese Klassen sind "Subject", "Observer", "ConcreteSubject" und "ConcreteObserver".
Dieses Muster ist immer dann anzuwenden, wenn ein Objekt über die Änderung eines
anderen Objekt in Kenntniss gesetzt werden muss. Ein Beispiel dafür ist eine
grafische Oberfläche, die Werte anzeigen soll, die sich im laufenden Betrieb
ändern können. So gibt es hier einen "Observer", der die Veränderungen wahrnimmt
und diese dann dementsprechend behandelt. Dabei gibt es verschiedene
Möglichkeiten den veränderten Status mitzuteilen.
Sobald sich der Status desd Subjektes ändert, werden alle Beobachter informiert. Entweder werden
alle Daten zu diesem Zeitpunkt mitgeschickt, oder erst später, sodass nur eine
Benachrichtigung erfolgt. Eine weitere Möglichkeit ist, dass der Beobachter selbstständig nach Veränderungen fragt. In unserem Beispiel teilt das Subject seine Veränderung dem bzw. den Beobachtern mit.
Das folgende Beispiel zeigt, wie sich die Beobachter beim Subject anmelden und Veränderungen
mitbekommen.

    class Subject {
    public:
        void attach_Observer(
    	    shared_ptr<Observer> observer) = 0;
        void detach_Observer(
    	    shared_ptr<Observer> observer) = 0;
        void notify_Observer() = 0;
    };
 
    class ConcreteSubjekt : public Subject {
        vector<shared_ptr<Observer>> _observer;
        int   _value;
    public:
        ConcreteSubjekt() : _value(0) {}
 
        void attach_Observer(
    	    shared_ptr<Observer> observer) {
    	
        _observer.add(observer);
    }
    void detach_Observer(shared_ptr<Observer>
    	observer) {
    	
        auto pos = find_if(_observer.begin(), _observer.end(),
        	 [&](shared_ptr<Observer> const& b) { 
        	 	return *b == *observer;
         });
          
         if (pos != _observer.end()) 
         	_observer.erase(pos);
    }
    void notify_Observer() {
        for (auto& beo : _observer) {
            beo->set(_value);
        }
    }
 
    void setValue(int value) {
        _value = value;
        notify_Observer();
    }
    };
 
    class Observer {
        void set(int value) = 0;
    };
 
    class ConcreteObserver1 : public Observer {
    public:
        void set(int value) {
            out << "Observer 1 with value = " << value << "\n";
        }
    };
 
    class ConcreteObserver2 : public Observer {
    public:
        void set(int value) {
            out << "Observer 2 with value = " << value << "\n";
        }
    };
 
    int main() {
        shared_ptr<Subject> oneSubject(new KonkretesSubjekt());
        shared_ptr<Observer> observer1(
    		new ConcreteObserver1());
        shared_ptr<Observer> observer2(
    		new ConcreteObserver2());
 
        oneSubject->attach_Observer(observer1);
        oneSubject->attach_Observer(observer2);
 
        oneSubject->setValue(10);
        oneSubject->detach_Observer(observer1);
        oneSubject->setValue(20);
    }

Ein Nachteil des Observer Patterns ist der hohe Aufwand bei Änderungen am Subject. Hier muss dann auch
der Observer angepasst werden, was hohe Änderungskosten zur Folge hat.