
## Justificación técnica
Elegí el modo Red Interna porque esta prueba inicial no necesita salida
a internet. En este modo la VM solo puede comunicarse con otras VM
conectadas a la misma red interna, no accede al host, a mi red doméstica
ni a internet. No usé el modo Puente porque conecta la VM a mi
red física como un equipo más, con su propia IP, y eso expondría a mis
otros dispositivos si la VM se viera comprometida o ejecutara algo
malicioso. Usé NAT solo durante la instalación, para descargar lo
necesario para las Guest Additions.

## Configuración de red
![Configuración de red](red.png)

## Instantáneas
![Snapshot inicial](Instantaneas.png)
