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
Az útvonalat egy folyamatosan bővülő mátrixban rögzítjük. Amerre tart éppen a robot, annak megfelelően bővítjük a mátrixot.
```
def draw(hova):
    if hova == "fel":
        bovites(hova)
        ut[x_helye[0]-1][x_helye[1]] = "X"
        x_helye[0] -=1
    if hova == "le":
        bovites(hova)
        ut[x_helye[0]+1][x_helye[1]] = "X"
        x_helye[0] +=1
    if hova == "bal":
        bovites(hova)
        ut[x_helye[0]][x_helye[1]-1] = "X"
        x_helye[1] -=1
    if hova == "jobb":
        bovites(hova)
        ut[x_helye[0]][x_helye[1]+1] = "X"
        x_helye[1] +=1
```
Ahhoz, hogy pontosan le tudjuk térképezrobot nem teljes egy magnetométer nélkül.
Viszont mivel ezen eszköz nem állt rendelkezésre, ezért ezek nélkül kellett a robot feltérképezését létrehoznunk, így csak a szenzorok értékeiből próbálkozhatunk a térképezéssel, ezt mutatjuk most be.
A robot teszt adatokkal tökéletesen térképezi le a a bejárt útvonalat, ha lenne magnetometer, ahhoz tudnánk igazítani hogy éppen merre van tájolva, és akkor valós adatokkal is tökéletesen működne.

```
orientations = [[0, 3, 1], [1, 0, 2], [2, 1, 3], [3, 2, 0]]   # 0 = észak, 1 kelet, 2 dél, 3 nyugat
#szerkezet [orientation, previous(lista index szerint), nex(lista index szerint)]

def reorient(orientation, turn):
    if turn == -1:
        return orientations[orientations[orientation][1]][0]
    if turn == 1:
        return orientations[orientations[orientation][2]][0]       
    
orientation = 0
def move(hova, orientation):
    if orientation == 0: # Észak
        if hova == "előre":
            draw("fel")
        if hova == "balra":
            draw("fel")
            draw("bal")
        if hova == "jobbra":
            draw("fel")
            draw("jobb")
    if orientation == 1: # Kelet
        if hova == "előre":
            draw("jobb")
        if hova == "balra":
            draw("jobb")
            draw("fel")
        if hova == "jobbra":
            draw("jobb")
            draw("le")
    if orientation == 2: # Dél
        if hova == "előre":
            draw("le")
        if hova == "balra":
            draw("le")
            draw("jobb")
        if hova == "jobbra":
            draw("le")
            draw("bal")
    if orientation == 3: # Nyugat
        if hova == "előre":
            draw("bal")
        if hova == "balra":
            draw("bal")
            draw("le")
            draw(hova)
        if hova == "jobbra":
            draw("bal")
            draw("fel")
```
Így néz ki az általunk megvalósított betájolása, a robot menetirányának haladása közben. 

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

* Lista átkonvertálása kép formátumra
```
width = len(ut[0])
height = len(ut)
img = Image.new('RGB', [height,width], 255)
data = img.load()

ut2 = []
for i in range(len(ut)):
    ut2.append([])
    for j in range(len(ut[i])):
        if ut[i][j] == []:
            ut2[i].append(False)
            data[i,j] = (255, 255, 255)
        if ut[i][j] == 'X':
            ut2[i].append(True)
            data[i,j] = (0, 0, 0)

img = ImageOps.flip(img)
img = img.rotate(-90)
img.save('map.png')
```
A kép felbontásának mérete megegyezik a lista méretével. A listában ahol X volt, azt fekete pixelként jelenítjük meg, míg ahol '[]' karakter volt az fehér pixelként. A képet végül elforgatjuk a megfelelő megjelenítés miatt.

* Adatvizualizáció feltöltése képként twitterre
```
img = "/home/pi/Documents/Python/map.png"
media = api.media_upload(img)
tweet = "Ma is mentem egy jót"
post_result = api.update_status(status=tweet, media_ids=[media.media_id])
```
Az átkonvertált képet kiposztolja twitterre egy rövid üzenet kíséretében.