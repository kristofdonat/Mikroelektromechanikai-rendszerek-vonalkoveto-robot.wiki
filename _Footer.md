# Bevezetés
Az elkészült vonalkövető robothoz egy forrásfájlra van szükség, amellyel az egész robot programja lefut, és a roboton megtalálható gombbal indítható a program.

# Setup
Ahhoz, hogy a kódot kényelmesen lehessen használni, be kell állítani, hogy a raspberry pi boot folyamata után azonnal elinduljon. Ehhez a 'ROBOT.py' fájlt fel kell másolni a raspberry-re egy tetszőleges mappába, majd a következő sort kell a '.bashrc' fájl végéhez fűzni:
`sudo python /path_to_file/ROBOT.py`
