# Dag 1

* ## **LAB-øvelser:**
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

* **Installer en Server 2019 og lav et domain – oprettet mig selv som user på domain** 
* **Installeret en virtuel switch som Privat** 
* **Valgt Generation 2 virtuel maskine**
* **Valgt 2 GB i RAM (2048 Mb)**
* **Valgt 35 GB for Harddisk størrelse**
<Br/>

* **Installeret en Windows 10 client og meldt den ind i domain**
<Br/>

* **lavet en IP-plan for mit netværk** 
* **dokumentation i Notepad med hostname, ip-addresse, dns osv.**
<Br/>

* **Oprettet en ny bruger på mit domain på Domain Controller 1 (GUI)** 
* **Installeret en Server Core Domain Controller til mit domain (husket at opdatere dokumentationen)** 
* **installeret og promotet til DC vha. PowerShell:** 
```
Install-WindowsFeature AD-Domain-Services (ADDS installation) 
Install-ADDSDomainController -InstallDns -Credential (Get-Credential "CORP\Administrator") -DomainName "corp.contoso.com"(Promotion) 
```
* **Når den har synkroniseret med den 1. domaincontroller, lukkes 1. domain controller ned og jeg logger på med min nye bruger på min client**
* **Implementeret DHCP**

# Dag 4
* ## **Opgaver:**
* **Installeret 3 ekstra diske (SCSI - hver på 5 GB) i den virtuelle filserver jeg har installeret.** 
* **Startet serveren og lavet et RAID 0, (via brug af Disk Management)** 
* **Brudt RAID 0 og lavet et RAID 1 i stedet – tjekket forskellen i Disk Manageren** 
* **Brudt igen RAID 1 og etableret et RAID 5** 
* **RAID 5 drevet, drev D: Ændret i Diskmanageren så D bliver ledig til RAID5**
<Br/>

* **Oprettet en folder Home på filserveren og Sharet den (Full control til Everyone)**
* **Lavet en template user som har et personligt drev som drev H: som peger på Home folderen**
* **Oprettet brugerne Rip, Rap og Rup ud fra template-useren**
<Br/>

* **Oprettet 4 nye brugere**

i. Hardy Hardworker 

ii. Steen Smartesen 

iii. Sonja Striks 

iv. Stein Snyder

* **Oprettet 4 OU’er i ADUC, en for hver afdeling:**

i. Produktion/Hardy Hardworker 

ii. Salg/ Steen Smartesen 

iii. HR/Sonja Striks 

iv. Direktion/Stein Snyder

* **Oprettet Global Security Grupper for hver afdeling**
* **Oprettet Domain Local Security Grupper for hver afdeling, både Modify og Read**
* **Tilknyttet brugerne til globale grupper og gjort den globale gruppe til Member of domain local gruppe ved at følge IGDLA (Sørget for at hver bruger har Modify adgang til afdelingens folder)**
* **På den disk jeg har lavet som RAID 5: har jeg oprettet en folder kaldet Data, og sharet folderen. Under data folderen har jeg oprettet afdelingsfoldere:** 

· Produktion 

· Salg 

· HR 

· Direktion 

* **Der skal kun være adgang til disse foldere for Domain Local gruppe af samme navn**
* **Sørget for at hver bruger får adgang til Data share via et netværks drev X:**
* **Hver bruger har fået en personlig folder tilknyttet som drev H:**
<Br/>

* **Oprettet en ny folder på Data share som hedder Fælles**
* **Rettighederne til Fælles folder har jeg sat sådan at:**

i. Alle brugere kan læse og skrive i alle filer 

ii. Men de må kun slette de filer de selv har oprettet

* **Oprettet en fil for hver bruger**
* **Slået Access Based Enumeration til således at brugerne kun kan se de folder hvortil de har adgang**
* **Kørt kommandoen icacls d:\data\fælles /t – for at få vist rettigheder på alle filer i fælles-folderen (skal køres fra Filserveren)**

# Dag 5-6-7-8

Jeg nåede ikke at blive færdige med disse dages opgaver

# Dag 9

Praktisk test

# Dag 10

Evaluering + Kahoot 