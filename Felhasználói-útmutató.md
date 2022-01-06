# Felhasznált eszközök
* Raspberry Pi Model B a vezérléshez
* 9V-os elem és gyári elemcsatlakozó a motorok működtetéséhez
* 2 db TCRT5000 IR reflex követő érzékelő modul a vonalkövetéshez
* Breadboard (próbapanel az összeköttetéshez, a forrasztások elkerülése miatt)
* 2 db DC motor (a két hátsó kerék meghajtásához)
* H-hidas (léptető)motor L298N vezérlő board (DC motorok vezérléséhez)
* 1 db nyomógomb (a főprogram indításához)
* x!! db 20 cm-es anya-anya breadboard jumper kábel
* x!! db 20 cm-es anya-apa breadboard jumper kábel
* x!! db 10 cm-es anya-apa breadboard jumper kábel
* x!! db 10 cm-es apa-apa breadboard jumper kábel
* Hűtőborda a Raspberryhez
* 2 db hátsó kerék (3D-s nyomtató használatával)
* 1 db fémkerék (fémből készült golyó egy foglalatban első keréknek)

***
# Összeszerelés
1. DC motorok csatlakoztatása a motorvezérlőhöz 

2-2 db 20 cm-es anya-apa jumper kábellel összekötjük a motorvezérlővel úgy, hogy az anya végeit lecsípjük és ráfűzzük a motorok érintkezőjére, míg az apa végeit csatlakoztatjuk a motorvezérlő OUT1 - OUT2 (bal motor), OUT3 - OUT4 (jobb motor), pinjeihez (először csavarhúzóval meglazítjuk a pineket, majd beillesztjük az apa végeket, végül visszazárjuk a pineket).

2. Az elem csatlakoztatása a motorvezérlőhöz

Az elemcsatlakozót összeillesztjük az elemmel, majd a negatív végét a motorvezérlő Ground (GND) pinjébe, a pozitív végét a +12V-os pinjébe helyezzük, ugyanazzal a módszerrel, mint a motorok csatlakoztatásánál.

3. Motorvezérlő csatlakoztatása a Raspberryhez

4 db 20 cm-es anya-anya kábellel összekötjük a motorvezérlőt a Raspberryvel a következőképpen: IN1 - IN2 (bal motor) motorvezérlő pinek, a Raspberry GPIO5 - GPIO6 pinjeihez, ugyanígy a IN3 - IN4 pinek a GPIO23 - GPIO24 pinekhez.

4. Szenzorok csatlakoztatása a próbapanelhez majd a Raspberryhez

5. 

6. 

7. 