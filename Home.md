 # Matee-Poster - Ein lokaler Drahtlos-Webserver
## Vorbemerkung
Der Matee-Poster Drahtlos-Webserver befindet sich zur Zeit in der
Testphase. Der Matee-Poster läuft unter Raspbian Stretch auf einem
Raspberry pi 3B. 

Zunächst bestand das Problem, dass der hostapd-DAEMON beim booten nicht starten wollte.
Die Datei hostapd.service zeigte auf /dev/null. Was die Ursache für diese Misskkonfiguration
war, ist mir bis heute nicht bekannt. Das Problem tritt bei jeder Neuinstallation auf und kann dadurch 
beseitigt werden indem man den symbolischen link nach /dev/null löscht und den hostapd erneut im 
debub-Modus startet. Danach sucht sich das Programm den richtigen Pfad zur hostapd.service Datei.

Bei der Lösung des Problems haben mir die Seiten von Debian Stretch zum Thema systemctl sehr geholfen.
https://wiki.debian.org/systemd 

