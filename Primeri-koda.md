**Primer 1: Osvetljavanje svih sijalica jednu po jednu**

```cpp
#include <StairLighting.h>

int pins[] = {2, 3, 4, 5}; // Pinovi koji su povezani sa sijalicama
int numLights = sizeof(pins) / sizeof(pins[0]);

StairLighting stairLights(pins, numLights);

void setup() {
  stairLights.pocetak();
}

void loop() {
  stairLights.efekat3(200); // Osvetljavanje svih sijalica jednu po jednu
  delay(1000); // Sačekaj 1 sekundu između efekata
}
```

**Primer 2: Paljenje svetla jedno po jedno, a zatim ih gasiti jedno po jedno**

```cpp
#include <StairLighting.h>

int pins[] = {2, 3, 4, 5}; // Pinovi koji su povezani sa sijalicama
int numLights = sizeof(pins) / sizeof(pins[0]);

StairLighting stairLights(pins, numLights);

void setup() {
  stairLights.pocetak();
}

void loop() {
  stairLights.efekat4(300); // Paljenje svetla jedno po jedno, a zatim ih gasiti jedno po jedno
  delay(1000); // Sačekaj 1 sekundu između efekata
}
```

**Primer 3: Paljenje svetla od poslednje ka prvoj, a zatim ih gasiti od poslednje ka prvoj**

```cpp
#include <StairLighting.h>

int pins[] = {2, 3, 4, 5}; // Pinovi koji su povezani sa sijalicama
int numLights = sizeof(pins) / sizeof(pins[0]);

StairLighting stairLights(pins, numLights);

void setup() {
  stairLights.pocetak();
}

void loop() {
  stairLights.efekat6(200); // Paljenje svetla od poslednje ka prvoj, a zatim ih gasiti od poslednje ka prvoj
  delay(1000); // Sačekaj 1 sekundu između efekata
}
```

Ovi primeri demonstriraju nekoliko različitih efekata paljenja svetla. Možete eksperimentisati sa vremenom kašnjenja i redosledom pinova kako biste prilagodili efekte prema vašim potrebama. Uverite se da ste pravilno definisali pinove koji su povezani sa sijalicama i da ste inicijalizovali objekat `StairLighting` u `setup()` funkciji.

Molim vas, imajte na umu da su ovi primeri samo ilustrativni i da možete prilagoditi kod prema vašim specifičnim zahtevima i načinu povezivanja sijalica.