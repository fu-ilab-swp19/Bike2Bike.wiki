### Ziel des Projekts 
Wir wollen die Navigation bei Fahrradtouren verbessern. Eine Tour besteht aus einem Gruppenführer und einer beliebigen Anzahl Teilnehmern. Der Gruppenführer gibt die Strecke an und kann den Teilnehmern mit zwei Knöpfen an seinem Lenkern die Richtung zum Abbiegen angeben. Das Signal wird dann von den Teilnehmern weitergereicht und per Vibration, Ton oder Leuchtsignal ausgegeben (bspw. Vibration am linken Lenker für das Linksabbiegen).

Die Teilnehmer selbst können signalisieren, wenn ihr Abstand zur restlichen Gruppe zu groß wird. Sie können ein "Langsamer"-Signal an den Gruppenführer abgeben.

### Realisierung der Idee
### Bauteile
* 4x Airfy Beacon (https://doc.riot-os.org/group__boards__airfy-beacon.html)
* Zum Flashen: Segger's JLink ODER STM's STLink (gerne 2x)
* 4x USB to Serial Adapter - TTL Serial(Shellzugriff)
* 20x Taster 
* 16x RGB-LED (3-Pin)
* Kupferschaltdraht Rolle 0,5mm (1x Rot 1x Schwarz) 