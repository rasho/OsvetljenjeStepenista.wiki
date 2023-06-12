# Stair Lighting biblioteka za Arduino

Dobrodošli na Wiki stranicu Stair Lighting biblioteke za Arduino! Ova biblioteka omogućava jednostavnu kontrolu osvetljenja stepenica pomoću Arduina. Ovde možete pronaći detaljne informacije o korišćenju biblioteke, objašnjenje funkcija i primere koda.

## Sadržaj

1. [Instalacija](#instalacija)
2. [Korišćenje](#korišćenje)
3. [Efekti paljenja svetla](#efekti-paljenja-svetla)
4. [Primeri koda](#primeri-koda)
5. [FAQ](#faq)
6. [Podrška](#podrška)

## Instalacija

Da biste instalirali Stair Lighting biblioteku, pratite sledeće korake:

1. Otvorite Arduino IDE.
2. Kliknite na "Sketch" meni, a zatim izaberite "Include Library" i "Add .ZIP Library".
3. Odaberite preuzeti `StairLighting.zip` fajl.
4. Biblioteka će biti instalirana i spremna za upotrebu.

## Korišćenje

### Pravljenje objekta

Pre korišćenja biblioteke, prvo treba da kreirate objekat `StairLighting` i definišete pinove koji su povezani sa sijalicama:

```cpp
#include <StairLighting.h>

int pins[] = {2, 3, 4, 5}; // Pinovi koji su povezani sa sijalicama
int numLights = sizeof(pins) / sizeof(pins[0]);

StairLighting stairLights(pins, numLights);
```

### Inicijalizacija

Pre upotrebe biblioteke, morate da inicijalizujete pinove i podešavanja:

```cpp
void setup() {
  stairLights.pocetak();
  // Ostali kod setup() funkcije
}
```

### Paljenje svetla

Za paljenje svetla, koristite odgovarajuću funkciju efekta i prosledite vreme kašnjenja između svake promene stanja svetla:

```cpp
void loop() {
  stairLights.efekat1(200); // Efekat 1, vreme kašnjenja 200ms
  delay(1000); // Sačekaj 1 sekundu između efekata
  stairLights.efekat2(300); // Efekat 2, vreme kašnjenja 300ms
  delay(1000); // Sačekaj 1 sekundu između efekata
  // Ostali efekti i kod loop() funkcije
}
```

## Efekti paljenja svetla

Biblioteka pruža sledeće efekte paljenja svetla:

- `efekat1(vremeKasnjenja)`: Paljenje svetla jedno po jedno.
- `efekat2(vremeK

asnjenja)`: Osvetljavanje svih sijalica odjednom, zatim gašenje.
- `efekat3(vremeKasnjenja)`: Osvetljavanje svih sijalica jednu po jednu, zatim gašenje istim redosledom.
- `efekat4(vremeKasnjenja)`: Paljenje svetla jedno po jedno, a zatim ih gasiti jedno po jedno.
- `efekat5(vremeKasnjenja)`: Paljenje parnih i neparnih sijalica naizmenično.
- `efekat6(vremeKasnjenja)`: Paljenje svetla od poslednje ka prvoj, a zatim ih gasiti od poslednje ka prvoj.
- `efekat7(vremeKasnjenja)`: Paljenje svih sijalica od prvog ka poslednjem, a zatim ih gasiti od prvog ka poslednjem.
- `efekat8(vremeKasnjenja)`: Paljenje svih sijalica od prvog ka poslednjem, a zatim ih gasiti od poslednjeg ka prvom.
- `efekat9(vremeKasnjenja)`: Paljenje svetla jedno po jedno, a zatim ih gasiti jedno po jedno, istim redosledom, ali u suprotnom smeru.
- `efekat10(vremeKasnjenja)`: Paljenje svetla od poslednje ka prvoj, a zatim ih gasiti jedno po jedno.

Zamijenite `vremeKasnjenja` sa željenim vremenom kašnjenja između promene stanja svetla (u milisekundama).

## Primeri koda

U [primeri_koda](https://github.com/vaš-nalog/StairLighting/wiki/primeri_koda) direktorijumu možete pronaći nekoliko primera koda koji demonstriraju različite načine upotrebe biblioteke.

## FAQ

Posetite [FAQ](https://github.com/rasho/OsvetljenjeStepenista/wiki/FAQ) stranicu da biste pronašli odgovore na često postavljana pitanja o biblioteci.

## Podrška

Ako imate bilo kakva pitanja, problema ili predloge, slobodno otvorite novu temu na [Discussions](https://github.com/vaš-nalog/StairLighting/discussions) stranici.

---

Autor: Vaše ime
```

Ovaj primer obuhvata osnovne sekcije koje možete dodati na Wiki stranicu. Možete dodati dodatne sekcije ili informacije koje smatrate korisnim za vaš projekat. Takođe, nemojte zaboraviti da prilagodite linkove i informacije prema stvarnom repozitorijumu i vašem GitHub nalogu.