# Programiranje u Javi – vježbe

Faris Gazibegović, IPI Akademija Tuzla

## O kursu

Repozitorij sadrži moje vježbe iz predmeta **Programiranje u Javi** na IPI Akademiji Tuzla
(Informatika i računarstvo). Vježbe idu od osnova jezika (varijable, tipovi podataka, operatori)
do objektno orijentisanog programiranja: klase, nasljeđivanje, polimorfizam, nadjačavanje metoda,
rad s kolekcijama, sortiranje (`Comparable` i `Comparator`) i rad s datotekama.

## Zadaci

| Zadatak | Fajl |
|---|---|
| 1. Varijable i tipovi podataka | `src/VarijablaPrimjer.java` |
| 2. Izrazi i operatori | `src/OperatoriPrimjer.java` |
| 3. Case Study 1 - Employee i Manager | `src/Employee.java`, `src/Manager.java`, `src/Main.java` |
| 4. Challenge za EMS – Zadatak 1 | `EMS/src/ems/Employee.java`, `EMS/src/ems/Manager.java`, `EMS/src/ems/Intern.java`, `EMS/src/ems/PartTimeEmployee.java`, `EMS/src/ems/Main.java` |
| 5. Comparable i Comparator | `src/Employee.java`, `src/Main.java` |

## EMS – Employee-Manager System

Folder `EMS/` je samostalni mini-projekat: konzolni sistem za upravljanje zaposlenicima.

- hijerarhija klasa `Employee` → `Manager`, `Intern`, `PartTimeEmployee`, svaka s vlastitom metodom `work()` (polimorfizam)
- učitavanje zaposlenika iz tekstualne datoteke i spremanje nazad u isti format
- izračun ukupnih troškova plata (uključujući bonuse menadžera)
- sortiranje zaposlenika po plati (silazno)
- izbor „zaposlenika mjeseca“ (najveća ukupna plata)

Detaljan opis i format datoteke nalaze se u [`EMS/README.md`](EMS/README.md).

## Tehnologije

- Java (JDK 11 ili noviji)
- IntelliJ IDEA
- standardna biblioteka: `java.util` (kolekcije), `java.io` (rad s datotekama), `java.time`
- Git i GitHub

## Kako pokrenuti

**IntelliJ IDEA**

1. Klonirati repozitorij:
   ```
   git clone https://github.com/farisgazibegovic/Java-vjezba-IPI.git
   ```
2. Otvoriti folder u IntelliJ IDEA.
3. Pokrenuti željenu klasu s `main` metodom (npr. `src/Main.java` ili `EMS/src/ems/Main.java`).

**Komandna linija**

Vježbe iz `src/`:
```
javac -d out src/*.java
java -cp out Main
```

EMS:
```
cd EMS
javac -d out src/ems/*.java
java -cp out ems.Main
```

Programi čitaju i pišu tekstualne datoteke (`employeedata.txt`, `employees.txt`) u folderu iz kojeg su pokrenuti.
