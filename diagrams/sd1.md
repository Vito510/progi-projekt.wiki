```mermaid
zenuml
    title Ulogiranje i registracija
    @Actor K as "Korisnik"
    @VirtualMachine A as "Aplikacija"
    @CloudStorage P as "Poslužitelj"
    @CloudSQL B as "Baza podataka"
    @GoogleSecurity O as "OAuth2.0"

    K->A."prijava" {
        P."prosljeđivanje podataka za prijavu" {
            "postoji li profil" = B."pretraga profila"
            if ("profil postoji") {
                P->O."autentifikacija"
                return "završena prijava"
                A->A."izgradnja stranice profila"
                A->K: prikaz stranice profila
            } else {
                return "profil ne postoji"
                A->K: preusmjeravanje na registraciju
            }
        }
    }

    K->A."registracija" {
        P."prosljeđivanje podataka o registraciji" {
            B."stvaranje profila"
            O."autentifikacija"
            return "završena prijava"
        }
        "izgradnja stranice profila"
        return "prikaz stranice profila"
    }
```