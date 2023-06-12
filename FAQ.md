# Često postavljana pitanja (FAQ)

Ovde možete pronaći odgovore na neka često postavljana pitanja o Stair Lighting biblioteci.

## 1. Kako da povežem sijalice sa Arduinom?

Svaka sijalica se vezuje za jedan pin na Arduino ploči. Definišite pinove u nizu i prosledite taj niz biblioteci prilikom kreiranja objekta `StairLighting`.

## 2. Da li je moguće koristiti LED traku umesto pojedinačnih sijalica?

Trenutno, biblioteka podržava samo pojedinačne sijalice. Međutim, možete prilagoditi kod da podržava LED traku sa više svetlosnih elemenata.

## 3. Kako mogu promeniti redosled paljenja svetla?

Efekte paljenja svetla možete prilagoditi prema vašim potrebama tako što ćete menjati redosled paljenja pinova u nizu `pins` prilikom kreiranja objekta `StairLighting`.

## 4. Mogu li koristiti druge biblioteke zajedno sa Stair Lighting bibliotekom?

Da, možete koristiti i druge biblioteke zajedno sa Stair Lighting bibliotekom. Pazite da nema konflikta u upotrebi pinova.

## 5. Kako mogu prilagoditi brzinu efekata paljenja?

Svaki efekat prihvata parametar `vremeKasnjenja`, koji predstavlja vreme kašnjenja između promene stanja svetla (u milisekundama). Podesite to vreme prema vašim željama.

## 6. Da li je moguće dodati nove efekte paljenja svetla?

Da, možete dodati nove efekte paljenja svetla prilagođavajući kod biblioteke. Pogledajte implementaciju postojećih efekata kao primer i dodajte nove funkcije sa željenim obrascima paljenja.

## 7. Imam problem prilikom instalacije biblioteke. Kako da rešim?

Uverite se da ste pravilno instalirali biblioteku koristeći uputstva u [README](https://github.com/vaš-nalog/StairLighting/blob/main/README.md) fajlu. Ako i dalje imate probleme, otvorite novu temu na [Discussions](https://github.com/vaš-nalog/StairLighting/discussions) stranici i opišite svoj problem što detaljnije.

## 8. Kako da doprinesem razvoju biblioteke?

Ako želite da doprinesete razvoju biblioteke, možete otvoriti "Pull request" sa vašim promenama ili dodacima. Predloge, ideje i povratne informacije takođe možete podeliti na [Discussions](https://github.com/vaš-nalog/StairLighting/discussions) stranici.

Ako imate dodatna pitanja ili probleme, slobodno postavite novo pitanje na [Discussions](https://github.com/vaš-nalog/StairLighting/discussions) stranici.

--- 

Autor: Radenko Bogdanovic
