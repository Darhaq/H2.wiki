# Dag 1

* **LAB-øvelser:**
* **Hentede ISO-filer så jeg kunne implentere en Server 2012 på den virtuelle maskine (Hyper-V)**
* **Installere serveren og færdiggøre indstillingerne som fremgår af installeringen såsom at opsætte sprog, vælge en drive, sætte password osv.**
* **Logget ind som Administrator med password: Passw0rd (hvilket fremover skulle være koden til alt det jeg lavede)**
* **Ændre dato og tid**
* **Hver gang man sætter en domæne op skal man huske tre ting: Ændre Computer name, sætte IP op og til sidst tilføje serveren til domænet (i mit tilfælde var computer name: LON-SVR3 og domænet: adatum.com)**
* **Efter det hele var opsat, skulle jeg logge ind som adatum\Administrator**
</br>

* **Dernæst opsatte jeg endnu en server 2012 men denne gang som en core**
* **Der skal gøres det samme på Core men nu i stedet for at gøre det fysisk, skal man gøre det med commands**
* **Andre forskelle såsom forskelligt computer name, forskellige IP adresser, plus der sættes en DNS addresse som peger på DNS addressen til min LON-SVR3**
* **Efter alt er sat op, tjekkes der om der kan pinges, og det kunne der godt hvilket betyder at de 2 servere nu kan kommunikere med hinanden**
</br>

* **Så skulle jeg manage servers, og det første jeg gjorde var at lave en server group som jeg tilføjede min 2 servere i**
* **Startede perfomance counters**
* **tilføjede roles/features til mine to servere såsom Webserver role (IIS) og Windows server backup, Windows Authentication og konfigurede dem**
* **Noget ala ligenende med Powershell commands**
 
# Dag 2

* **LAB-øvelser:**
* **Installere ADDS rolle i domain controller**
* **Promote server til domain controller og konfigurationer herunder**
* **Konfigurer en server som en global katalogserver**
</br>

* **Installation af en domænecontroller ved hjælp af IFM**
* **Brug ntdsutil-værktøjet til at generere IFM**
```
Ntdsutil
Activate instance ntds
Ifm
Create sysvol full c:\ifm
```
* **Tilføj AD DS-rollen til medlemsserveren (LON-SVR2)**
* **Brugt IFM til at konfigurere en medlemsserver som en ny domænecontroller**
```
Robocopy k: c:\ifm /copyall /s
```
* **Derefter promotes denne server også til domainet og sørget for at den er medlem af adatum.com domain**
<Br/>

* **Lave en OU**
* **Lave global grupper**
* **Sætte forskellige users ind i deres respektive grupper**
* **Delegate Kontrol**
<Br/>

* **Oprettelse af user templates**
* **Folders og shares**
* **Properties**
* **Oprettelse af users og groups via Powershell**

# Dag 3

