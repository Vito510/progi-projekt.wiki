
# Dnevnik sastajanja

> Kontinuirano osvježavanje
> 
> U ovom dijelu potrebno je redovito osvježavati dnevnik sastajanja/tjedni izvještaj aktivnosti prema predlošku.
> Cilj predstaviti kratki opis ključnih sastanaka, **donesenih odluka** i zaduženja s tjednih sastanaka.

<details>
<summary>1. Sastanak</summary>

- Datum: 18. listopada 2025.
- Prisustvovali: V. Čuić, M. Golub, A. Zulim, T. Karalić, M. Dorčić, V. Grančić, M. Kesar
- Teme sastanka:
    - Uspostavljena Discord grupa svih članova
    - Podjela zadataka i odgovornosti članova tima
        - Vito Čuić: Voditelj tima, Fullstack, Dokumentacija
        - Martin Golub: Frontend
        - Antonio Zulim: Backend
        - Tin Karalić: Backend
        - Marko Dorčić: Baza podataka, Backend
        - Vinko Grančić: Fullstack
        - Matheo Kesar: Frontend
    - Popunjen README
    - Početak izrade dokumentacije
</details>

<details>
<summary>2. Sastanak</summary>

- Datum: 21. listpoada 2025.
- Prisustvovali: V. Čuić, M. Golub, A. Zulim, M. Dorčić, M. Kesar
- Teme sastanka: 
    - Demonstracija prve funkcionalnosti među timom
    - Definiranje tehnologija (framework, library)
</details>

<details>
<summary>3. Sastanak</summary>

- Datum: 25. listopada 2025.
- Prisustvovali: V. Čuić, M. Golub, M. Kesar
- Teme sastanka:
    - Popunjavanje nefunkcijskih zahtjeva
    - Rasprava o implementaciji vanjskih usluga
    - Popunjavanje dioničara
</details>

<details>
<summary>4. Sastanak</summary>

- Datum: 2. studeni 2025.
- Prisustvovali: V. Čuić, A. Zulim
- Teme sastanka: 
    - Istraživanje alata za izradu dijagrama
    - Ispunjavanje obrazca uporabe
</details>

<details>
<summary>5. Sastanak</summary>

- Datum: 8. studeni 2025.
- Prisustvovali: V. Čuić, M. Golub, A. Zulim, M. Dorčić,  V. Grančić, M. Kesar
- Teme sastanka: 
    - Provjeravanje specifikacija zahtjeva sustava
    - Ispunjavanje 4. poglavlja
    - Detaljnija organizacija tima za pvri rok
        - **Vito Čuić**
            - Programiranje: voditelj tima, fullstack, deployment
            - Dokumentacija: opis projekta, obrasci uporabe, 4. poglavlje do organizacija aplikacije
        - **Martin Golub**
            - Programiranje: frontend, dizajn, 3D karta
            - Dokumentacija: funkcijski zahtjevi, plan projekta, nefunkcijski zahtjevi, dioničari, sekvencijski dijagrami, dijagram razreda
        - **Antonio Zulim**
            - Programiranje: backend, rute
            - Dokumentacija: opis projekta, obrasci uporabe, dijagram razreda
        - **Tin Karalić**
            - Programiranje: backend, backend login
            - Dokumentacija: 
        - **Marko Dorčić**
            - Programiranje: backend, baza podataka
            - Dokumentacija: baza podataka
        - **Vinko Grančić**
            - Programiranje: fullstack, frontend login
            - Dokumentacija: 
        - **Matheo Kesar**
            - Programiranje: frontend, 2D karta, statistika rute
            - Dokumentacija: obrasci uporabe, 4. poglavlje do organizacija aplikacije
</details>

# Plan rada

> Tablični/Gantt/Kanban prikaz 
> * Prikaz vremenskog plana rada ključnih aktivnosti (tjedna granulacija)
> * Uključuje akronime angažiranih članova tima

> [!NOTE]
> Dokumentacija o Mermaid Kanban dijagramima: https://mermaid.js.org/syntax/kanban.html
> 
> Dokumentacija o Mermaid Ganntt dijagramima: https://mermaid.js.org/syntax/gantt.html

```mermaid
kanban
    Ne treba još početi   
        Wiki 5. poglavlje
        Wiki 6. poglavlje
        Wiki 7. poglavlje
        Wiki 8. poglavlje
        Wiki 9. poglavlje
        Stvaranje staza
        Administrator uloga
    Treba početi raditi
        Wiki 4. poglavlje @{priority: 'Very High'}
    Trenutno se radi
        Wiki 3. poglavlje @{priority: 'Very High', assigned: 'Čuić, Zulim, Golub'}
        3D Karta @{assigned: 'Golub'}
        Baza podataka @{assigned: 'Dorčić', priority: 'Very High'}
        Login frontend @{assigned: 'Grančić', priority: 'Very High'}
        Backend posluživanje @{assigned: 'Zulim', priority: 'Very High'}
        2D Karta @{assigned: 'Kesar'}
    Napravljeno
        Uspostava Wiki i GitHub @{assigned: 'Golub, Čuić'}
        Wiki 1. poglavlje @{assigned: 'Čuić, Zulim'}
        Wiki 2. poglavlje @{assigned: 'Golub, Čuić, Kesar'}
        Dizajn/stil stranica @{assigned: 'Golub'}
```

```mermaid
gantt
    title Raspored 
    dateFormat DD-MM-YYYY

    section Tjedni Raspored
        Rok predaje prvi ciklus                                                                                 : vert, 14-11-2025, 0d
        Formiranje timova, zadavanje zadataka. Osmišljavanje vlastitog zadatka                                  : t1, 29-09-2025, 7d
        Proučavanje zadatka, uspostava GitHuba i Wiki                                                           : t2, after t1, 7d
        Razrada specifikacije programske potpore                                                                : t3, after t2, 7d
        Detaljno modeliranje i dokumentiranje  funkcijskih i nefunkcijskih zahtjeva.                            : t4, after t3, 7d
        Oblikovanje arhitekture sustava, planiranje implementacije                                              : t5, after t4, 7d
        Implementacija login + jedna funkcionalnost, Planiranje uporabe javnog poslužitelja                     : t6, after t5, 7d
        Osnovno ispitivanje implementiranih funkcionalnosti. Objavljivanje aplikacije na javnom poslužitelju.   : t7, after t6, 7d
        Međuispiti                                                                                              : tm, after t7, 21d
        Analiza, retrospektiva i planiranje iteracija. Iterativna implementacija projekta.                      : t8, after tm, 7d
        Implementacija ključnih FZ. Definiranje ispitnih slučajeva.                                             : t9, after t8, 7d
        Iterativna implementacija i kontinuirano ispitivanje. Timska analiza implementacije.                    : t10, after t9, 7d
        Provođenje ispitivanja aplikacije. Dokumentiranje ispitivanja programske potpore.                       : t11, after t10, 7d
        Dovršetak implementacije i projektne dokumentacije. Puštanje završne inačice na javni poslužitelj.      : t12, after t11, 7d
        Drugo bodovanje projekta i usmeno ispitivanje                                                           : t13, after t12, 7d
        Završni ispiti                                                                                          : tz, after t13, 14d
        Rok predaje projekta i prezentacije                                                                     : vert, 21-01-2026, 0d

    section Sastanci
        1. Sastanak : milestone, 18-10-2025, 0d
        2. Sastanak : milestone, 25-10-2025, 0d
        3. Sastanak : milestone, 08-11-2025, 0d
```

# Tablica aktivnosti

> Kontinuirano osvježavanje
> 
> Napomena: Doprinose u aktivnostima treba navesti u satima po članovima grupe po aktivnosti. Potrebno je navesti koliko je sati koja osoba uložila u pojedinu komponentu, možete oblikovati tablicu ili ispisati za svaku osobu.

> <details>
> <summary>Primjer komponenti aktivnosti</summary>
> 
> * Upravljanje projektom
> * Opis projektnog zadatka
> * Funkcionalni zahtjevi
> * Opis pojedinih obrazaca
> * Dijagram obrazaca
> * Sekvencijski dijagrami
> * Opis ostalih zahtjeva
> * Arhitektura i dizajn sustava
> * Baza podataka
> * Dijagram razreda
> * Dijagram stanja
> * Dijagram aktivnosti
> * Dijagram komponenti
> * Korištene tehnologije i alati
> * Ispitivanje programskog rješenja
> * Dijagram razmještaja
> * Upute za puštanje u pogon
> * Dnevnik sastajanja
> * Zaključak i budući rad
> * Popis literature
> * Dodatne stavke kako ste podijelili
> * izradu aplikacije
> * npr. izrada početne stranice
> * izrada baze podataka
> * spajanje s bazom podataka
> * izrada prezentacije
> </details>

```mermaid
gantt
    title Aktivnost
    dateFormat DD-MM-YYYY

    section Raspored
        Rok predaje projekta i prezentacije     : vert, 21-01-2026, 0d
        Početak semestra                        : milestone, 29-09-2025, 0d
        Međuispiti                              : 17-11-2025, 21d
        Završni ispiti                          : 02-02-2026, 14d
        Rok predaje prvi ciklus                 : vert, 11-11-2025, 0d

    section Sastanci
        1. Sastanak : milestone, 18-10-2025, 0d
        2. Sastanak : milestone, 25-10-2025, 0d
        3. Sastanak : milestone, 08-11-2025, 0d

    section Vito Čuić
        Uspostavljanje GitHuba : 06-10-2025, 1d
        Opis projekta : 18-10-2025, 1d
        Opis projekta : 21-10-2025, 1d
        Nefunkcijski zahtjevi i dionici : 25-10-2025, 1d
        UML dijagrami : 01-11-2025, 1d

    section Martin Golub
        Demo 3D prikaza : 01-10-2025, 5d
        Razvoj algoritma za 3D prikaz : 06-10-2025, 6d
        Obrada podataka o reljefu : 15-10-2025, 5d
        Funkcijski zahtjevi : 20-10-2025, 1d
        Plan rada : 24-10-2025, 1d
        Nefunkcijski zahtjevi i dionici : 25-10-2025, 1d
        Dizajn stranica : 26-10-2025, 5d
        Implementacija React biblioteke : 31-10-2025, 3d
        Integracija 3D prikaza u React : 05-11-2025, 3d
        Sekvencijski dijagrami : 08-11-2025, 1d

    section Antonio Zulim
        Opis projekta : 21-10-2025, 1d
        UML dijagrami : 01-11-2025, 1d
        Osnovni backend API callovi i modeli : 06-11-2025, 1d

    section Tin Karalić
        Opis projekta : 21-10-2025, 1d

    section Marko Dorčić

    section Vinko Grančić
        Dizajn login stranice : 04-11-2025, 1d

    section Matheo Kesar
        Opis projekta : 21-10-2025, 1d
        Nefunkcijski zahtjevi i dionici : 25-10-2025, 1d
        Obrasci uporabe: 02-11-2025, 1d
        Osnovna implementacija 2D karte : 05-11-2025, 1d
```

- **Vito Čuić**
    - Prvi sastanak `2h`
    - Treći sastanak `2h`
    - UML dijagrami `3h`
    - Peti sastanak `2h`
- **Martin Golub**
    - Temeljni algoritam za 3D prikaz `8h`
    - Obrada podataka o reljefu `10h`
    - Prvi sastanak `2h`
    - Funkcionalni zahtjevi `3h`
    - Plan rada `3h`
    - Treći sastanak `2h`
    - Dizajn i stil aplikacije `16h`
    - Implementacija React biblioteke `10h`
    - Integracija 3D prikaza u React `6h`
    - Sekvencijski dijagrami `4h`
    - Peti sastanak `2h`
- **Antonio Zulim**
    - Prvi sastanak `2h`
    - Opis projekta `2h`
    - UML dijagrami `3h`
    - Peti sastanak `2h`
- **Tin Karalić**
    - Prvi sastanak `2h`
- **Marko Dorčić**
    - Prvi sastanak `2h`
    - Peti sastanak `2h`
- **Vinko Grančić**
    - Prvi sastanak `2h`
    - Peti sastanak `2h`
- **Matheo Kesar**
    - Prvi sastanak `2h`
    - Treći sastanak `2h`
    - Obrasci uporabe `2h`
    - Peti sastanak `2h`

# Dijagram pregleda promjena 

> Prenijeti dijagram pregleda promjena nad datotekama projekta. Potrebno je na kraju
projekta generirane grafove s githuba prenijeti u ovo poglavlje dokumentacije. Dijagrami
za vlastiti projekt se mogu preuzeti s github.com stranice, u izborniku Repository, pritiskom
na stavku Contributors.

# Kjučni izazovi i rješenja

> Zaključno
>
> Opis izazova: Glavni izazovi tijekom projekta (npr. kašnjenje u razvoju, tehnički problemi).
> 
>Rješenja: Način na koji su izazovi riješeni, kao i naučene lekcije koje su doprinijele napretku tima.


