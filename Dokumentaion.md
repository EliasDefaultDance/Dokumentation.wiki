## Fysiska kablar

## IP Konfiguration
* Router    - 172.16.0.1
* Switch    - 172.16.0.2 - 172.16.0.5
* Server    - 172.16.0.6 - 172.16.0.7
* Accesspunkt    - 172.16.0.8 - 172.16.0.12 Pass phrase: Elochenergi@123
* Skrivare    - 172.16.0.13 - 172.16.0.23
* Övrigt        - 172.16.0.24 - 172.16.0.44
* DHCP Server0    - 172.16.0.45 - 172.16.1.254

## DHCP
* Default Gateway

## Windows Installation
1. Hyper-v, Skapa en ny server
2. Ge servern ett namn, Gen 2, Dynamiskt minne, Standardväxel
3. Skapa en virtuall hårddisk minnst 15 GB
4. Klicka på "Installera ett operativsystem från en startbar avbildningsfil" - Välj ditt operativsystem (.ISO)
5. Godkänn
6. Välj språk för ditt OS
7. Välj standard (Skrivbordsmiljö)
8. Installera ditt OS
9. Välj ett lösenord (Elochenergi@123)

## Installera AD
1. Öppna Server Manager på din virtuella dator, Hantera
2. "Lägg till roller och funktioner"
3. Välj "Rollbaserad eller funktionsbaserad installation"
4. Välj en server bland listan av servrar
5. Lägg till "Active directory domain services" och "DNS-Server"
6. Lägg inte till något under funktioner
7. Nästa
8. Installera

## AD Konfiguration
1. Klicka på flaggan med den gula triangeln
2. Klicka på "Befodra den här servern till en domänkontrollant"
3. "Lägg till en ny skog" - Ge ett namn till din skog (Viktors.Vinklar)
4. Välj ett lösenord för återställning av katalog (Elochenergi@123)
5. Nästa
6. Välj Netbiosdomännamn (Viktors)
7. Nästa
8. Nästa
9. Installera