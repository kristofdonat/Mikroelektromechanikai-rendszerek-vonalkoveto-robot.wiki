# Felhasznált eszközök
* Raspberry Pi Model B a vezérléshez
* Powerbank (+typec kábel) a Raspberry áramellátásához
* 9V-os elem és gyári elemcsatlakozó a motorok működtetéséhez
* 2 db TCRT5000 IR reflex követő érzékelő modul a vonalkövetéshez
* Breadboard (próbapanel az összeköttetéshez, a forrasztások elkerülése miatt)
* 2 db DC motor (a két hátsó kerék meghajtásához)
* H-hidas (léptető)motor L298N vezérlő board (DC motorok vezérléséhez)
* 10 db 20 cm-es anya-anya breadboard jumper kábel
* 10 db 20 cm-es anya-apa breadboard jumper kábel
* 10 db 10 cm-es anya-apa breadboard jumper kábel
* 10 db 10 cm-es apa-apa breadboard jumper kábel
* Megjegyzés: Nem lesz szükség ennyi kábelra, de csak 10-es csomagokban kapható
* Hűtőborda a Raspberryhez
* 2 db hátsó kerék (3D-s nyomtató használatával)
* 1 db fémkerék (fémből készült golyó egy foglalatban első keréknek)
* Egy kisebb doboz, amibe majd belepakuljok a dolgokat
***
# Összeszerelés
1. DC motorok csatlakoztatása a motorvezérlőhöz 

2-2 db 20 cm-es anya-apa jumper kábellel összekötjük a motorvezérlővel úgy, hogy az anya végeit lecsípjük és ráfűzzük a motorok érintkezőjére, míg az apa végeit csatlakoztatjuk a motorvezérlő OUT1 - OUT2 (bal motor), OUT3 - OUT4 (jobb motor), pinjeihez (először csavarhúzóval meglazítjuk a pineket, majd beillesztjük az apa végeket, végül visszazárjuk a pineket).

![motor](https://github.com/kristofdonat/Mikroelektromechanikai-rendszerek-vonalkoveto-robot/blob/K%C3%A9pek/motor.jpg)

2. Az elem csatlakoztatása a motorvezérlőhöz

Az elemcsatlakozót összeillesztjük az elemmel, majd a negatív végét a motorvezérlő Ground (GND) pinjébe, a pozitív végét a +12V-os pinjébe helyezzük, ugyanazzal a módszerrel, mint a motorok csatlakoztatásánál.

3. Motorvezérlő csatlakoztatása a Raspberryhez

4 db 20 cm-es anya-anya kábellel összekötjük a motorvezérlőt a Raspberryvel a következőképpen: IN1 - IN2 (bal motor) motorvezérlő pinek, a Raspberry GPIO5 - GPIO6 pinjeihez, ugyanígy a IN3 - IN4 pinek a GPIO23 - GPIO24 pinekhez.

![Raspberry](https://github.com/kristofdonat/Mikroelektromechanikai-rendszerek-vonalkoveto-robot/blob/K%C3%A9pek/raspberry.jpg)

4. Szenzorok csatlakoztatása a próbapanelhez majd a Raspberryhez

A két szenzort belehelyezzük a próbapanel valamelyik betűvel jelzett oszlopába melyek 3-3 pint foglalnak el. Egy 10 cm-es apa-apa kábel egyik végét a szenzor GND pinjével megyegyező sorba helyezzük, másik végét a próbapanel kék színnel jelzett negatív oszlopába helyezzük. Ugyanígy járunk el a szenzor VCC pinjénél is, csak ott a próbapanel piros színnel jelzett pozítv oszlopába kötjük. Végül egy 20 cm-es anya-apa kábellel a szenzor OUT pinjét a Raspeberry GPIO17 pinjével összekötjük, ami majd a vonal bal oldalát fogja követni. Úgyanezekkel a módszerekkel járunk el a másik szenzor bekötésénél is, csak ott az OUT pint, a GPIO27 pinjébe kötjük, ami a vonal jobb oldalát fogja követni. A két szenzort végül kivezetjük 1-1 20 cm-es anya-apa kábellel a próbapanelből a könnyebb kezelhetőség érdekében.

![szenzor](https://github.com/kristofdonat/Mikroelektromechanikai-rendszerek-vonalkoveto-robot/blob/K%C3%A9pek/szenzor.jpg)

5. Próbapanel csatlakoztatása a Raspberryhez

Két darab 20 cm-es anya-apa kábel segítségével biztosítjuk az áramellátást a próbapanelnak. Az egyik kábel anya végét beledugjuk a Raspberry 5V Power pinjébe (jobb oldalon a legfelső pin), az apa végét pedig a próbapanel pirossal jelzett pozitív oszlopának valamelyik pinjébe (célszerű a legelsőbe).
A másik kábel anya végét bedugjuk a Raspberry GROUND pinjébe, az apa végét végét pedig a próbapanel kékkel jelzett negatív oszlopának valamelyik pinjébe (célszerű a legelsőbe).

6. Belehelyezés dobozba

Egy-egy kisebb lyukat vágunk a dobozra a hátsó kerekeknek, ahol a DC motorokhoz csatlakoznak, melyek AutoCAD-ben lettek megtervezve, majd belerakjuk a doboz hátsó felébe motorokat és összeillesztjük őket.
Következő lépésnek belehelyezzük a motorvezérlőt, egy doboz darabkával elválasztva a DC motoroktól.
Utána ismét egy doboz darabkával elválasztva felülre elhelyezzük a Raspberryt.
Végül a doboz elején kivágunk két darab nyílást a szenzoroknak, és a próbapanelt belerakjuk a doboz elejébe úgy, hogy a szenzorok végei "kilógjanak" a dobozból.

![doboz](https://github.com/kristofdonat/Mikroelektromechanikai-rendszerek-vonalkoveto-robot/blob/K%C3%A9pek/doboz.jpg)

7. Tesztelés

Ezek után már csak áramforráshoz kell csatlakoztatni a Raspberryt (+ szigszalagot leragasztani, amin végigmegy), és elindítani rajta a programot.

![Kerék](https://github.com/kristofdonat/Mikroelektromechanikai-rendszerek-vonalkoveto-robot/blob/K%C3%A9pek/kerek.jpg)