# Bevezetés
Az elkészült vonalkövető robothoz egy forrásfájlra van szükség, amellyel az egész robot programja lefut. A robot kódja python nyelven íródott. Összesen két szálon fut, egy szál felel a robot irányításáért, egy másik szál pedig a robot útjának vizualizációjáért. Erre azért van szükség, hogy tudjuk, merre tart a robot.
***
# Setup
Ahhoz, hogy a kódot kényelmesen lehessen használni, be kell állítani, hogy a raspberry pi boot folyamata után azonnal elinduljon. Ehhez a 'ROBOT.py' fájlt fel kell másolni a raspberry-re egy tetszőleges mappába, majd a következő sort kell a '.bashrc' fájl végéhez fűzni:
`sudo python /path_to_file/ROBOT.py`
Ezek után a kód bootoláskor elindul majd az autón. Fontos megjegyezni, hogy indítás előtt a felhasználónak indítani kell egy hotspotot saját telefonjáról, mivel enélkül nem tudja elérni az online szolgáltatásokat. Ezeknek beállításai a következők:
* SSID: Oneplus 8 Pro
* password: 12345678
***
# Vonalkövetés
```
#robot konfiguráció
robot = Robot(left=(5, 6), right=(24, 23))
left_sensor = LineSensor(27)
right_sensor = LineSensor(17)

def motor_speed():
    while True:
        left_detect  = int(left_sensor.value)
        right_detect = int(right_sensor.value)
        
        if left_detect == 0 and right_detect == 0:
            left_mot = -0.7
            right_mot = -0.7

        if left_detect == 1 and right_detect == 1:
            left_mot = -0.7
            right_mot = -0.7
       
        if left_detect == 0 and right_detect == 1:
            left_mot = 0
            right_mot = -0.7

        if left_detect == 1 and right_detect == 0:
            right_mot = 0
            left_mot = -0.7

```
* Ha mindkét szenzor fehéret vagy fehéret érzékel, akkor előre megy mindkét motorral.
* Ha a jobb motor feketét érzékel, akkor a bal motorral megy előre, a jobb megáll.
* Ha a bal motor feketét érzékel, akkor a jobb motorral megy előre, a bal megáll.
* _A '-1'-es érték ne legyen megzavaró, ez a GPIO bemeneti értéke, a motor orientációjából adódóan megy előre_
***
# Útvonal vizualizációja

***
# Twitter kiiratás
```
def tweet(uzenet):
    auth = tweepy.OAuthHandler('kulcs','kulcs')
    auth.set_access_token('kulcs','kulcs')
    api = tweepy.API(auth)
    api.update_status(str(uzenet))
    print("sikeresen tweetelve az, hogy ", uzenet)
```
Ez a funkció bekér egy stringet, amit kiír.

```

```
