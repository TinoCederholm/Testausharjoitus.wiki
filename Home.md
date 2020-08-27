# Yleinen testausympäristö
Testausympäristö on virtualisoitu Windows 10 työasema. Virtualikoneen asetukset on seuraavassa taulukossa:

| Asetus | Arvo |
| ------ | ---- |
| VMWare Versio | 15.5 |
| Keskusmuisti | 2GB |
| Prosessoriytimien määrä | 2 Core | 
| Levytilaa | 60GB |
| Verkot | NAT 192.168.196.0/24 |
| Windows Versio | Win 10 Pro 64Bit 2004 |

## NAT verkon asetukset
Testauksessa tarvittavat palvelimet käyttävät osoitesarjaan `192.168.196.0/24` kuuluvia osoitteita. NAT-verkon IP-osoite voidaan muuttaa VMWare `Edit-valikosta` avaamalla `Network Editor`

![Kuvassa näkyy VMWaren Network Editori](https://github.com/TinoCederholm/Testausharjoitus/blob/master/Docs/Pictures/VirtualNetworkEditor.png)

Verkon IP-Osoitteen vaihtamiseen tarvitaan pääkäyttöoikeudet. Painamalla `Edit/Virtual Network Editor/Change settings` -painiketta ikkunaan lisätään osa, jossa osoitesarja ja maski voidaan vaihtaa.

![Kuvassa näkyy VMWaren Verkkoasetukset](https://github.com/TinoCederholm/Testausharjoitus/blob/master/Docs/Pictures/Verkkoasetukset.png)

## Käyttöjärjestelmä
Käyttöjärjestelmänä on Microsoft Windows 10 PRO 64 Bit käännös 2004.


