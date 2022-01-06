# Bevezetés
Az elkészült vonalkövető robothoz egy forrásfájlra van szükség, amellyel az egész robot programja lefut, és a roboton megtalálható gombbal indítható a program.

# Setup
Ahhoz, hogy a kódot kényelmesen lehessen használni, be kell állítani, hogy a raspberry pi boot folyamata után azonnal elinduljon. Ehhez a 'ROBOT.py' fájlt fel kell másolni a raspberry-re egy tetszőleges mappába, majd a következő sort kell a '.bashrc' fájl végéhez fűzni:
`sudo python /path_to_file/ROBOT.py`
Ezek után a kód bootoláskor elindul majd az autón. Fontos megjegyezni, hogy indítás előtt a felhasználónak indítani kell egy hotspotot saját telefonjáról, mivel enélkül nem tudja elérni az online szolgáltatásokat. Ezeknek beállításai a következők:
* SSID: Oneplus 8 Pro
* password: 12345678

# A Robot kódja
A robot kódja python nyelven íródott. Összesen két szálon fut, egy szál felel a robot irányításáért, egy másik szál pedig a robot útjának vizualizációjáért. Erre azért van szükség, hogy tudjuk, merre tart a robot.
A robot irányítása egy nagyon egyszerű kódon alapszik:

`        ## Stage 1

        if left_detect == 0 and right_detect == 0:

            left_mot = 1

            right_mot = 1

        ## Stage 2

        if left_detect == 0 and right_detect == 1:

            left_mot = -1
        if left_detect == 1 and right_detect == 0:
            right_mot = -1`
* Ha mindkét szenzor fehéret érzékel, akkor előre megy mindkét motorral
* Ha a jobb motor feketét érzékel, akkor a bal motorral megy előre
* Ha a bal motor feketét érzékel, akkor a jobb motorral megy előre
_A '-1'-es érték ne legyen megzavaró, ez a GPIO bemeneti értéke, a motor orientációjából adódóan megy előre_

