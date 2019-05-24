 # Matee-Poster - Ein lokaler Drahtlos-Webserver
## Vorbemerkung
Der Matee-Poster Drahtlos-Webserver befindet sich zur Zeit in der
Testphase. Der Matee-Poster läuft unter Raspbian Stretch auf einem
Raspberry pi 3B, derzeit in der Testphase. Es gibt noch ein paar Probleme,
die gelöst werden müssen. 
Eines davon stellte die veränderte Dateistruktur des Betriebssystems Raspbian Stretch dar.
Der hostapd Daemon startete nicht beim booten. Die Datei hostapd.service zeigte auf /dev/null

Nachdem die Datei hostapd.service an der richtigen Stelle lag, startete der Daemon wie es 
gewünscht wurde.