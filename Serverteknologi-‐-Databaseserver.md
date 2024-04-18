# SQL Database Opgave 

## Opretning af login og brugere
```SQL
-- Oprettet login for FilmProvider
CREATE LOGIN FilmProvider
WITH PASSWORD = 'Passw0rd';

-- Oprettet bruger i databasen og tilknyttet til login
USE FilmDB;
CREATE USER FilmProvider FOR LOGIN FilmProvider;

-- Tildelt kun INSERT-tilladelser til Filmtabel
GRANT INSERT ON dbo.Film TO FilmProvider;

-- Oprettet login for FilmManager
CREATE LOGIN FilmManager
WITH PASSWORD = 'Passw0rd2';

-- Oprettet bruger i databasen og tilknyttet til login
USE FilmDB;
CREATE USER FilmManager FOR LOGIN FilmManager;

-- Tildelt INSERT- og UPDATE-tilladelser til alle tabeller
GRANT INSERT, UPDATE ON SCHEMA::dbo TO FilmManager;
```

## Maintenance Database Backup
```SQL
USE [msdb]
GO

/****** Object:  Job [MaintenancePlanDatabaseBackup.Subplan_1]    Script Date: 26-02-2024 07:48:53 ******/
BEGIN TRANSACTION
DECLARE @ReturnCode INT
SELECT @ReturnCode = 0
/****** Object:  JobCategory [Database Maintenance]    Script Date: 26-02-2024 07:48:53 ******/
IF NOT EXISTS (SELECT name FROM msdb.dbo.syscategories WHERE name=N'Database Maintenance' AND category_class=1)
BEGIN
EXEC @ReturnCode = msdb.dbo.sp_add_category @class=N'JOB', @type=N'LOCAL', @name=N'Database Maintenance'
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback

END

DECLARE @jobId BINARY(16)
EXEC @ReturnCode =  msdb.dbo.sp_add_job @job_name=N'MaintenancePlanDatabaseBackup.Subplan_1', 
		@enabled=1, 
		@notify_level_eventlog=2, 
		@notify_level_email=0, 
		@notify_level_netsend=0, 
		@notify_level_page=0, 
		@delete_level=0, 
		@description=N'No description available.', 
		@category_name=N'Database Maintenance', 
		@owner_login_name=N'SKAB2-PC5\Tec', @job_id = @jobId OUTPUT
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
/****** Object:  Step [Subplan_1]    Script Date: 26-02-2024 07:48:54 ******/
EXEC @ReturnCode = msdb.dbo.sp_add_jobstep @job_id=@jobId, @step_name=N'Subplan_1', 
		@step_id=1, 
		@cmdexec_success_code=0, 
		@on_success_action=1, 
		@on_success_step_id=0, 
		@on_fail_action=2, 
		@on_fail_step_id=0, 
		@retry_attempts=0, 
		@retry_interval=0, 
		@os_run_priority=0, @subsystem=N'SSIS', 
		@command=N'/Server "$(ESCAPE_NONE(SRVR))" /SQL "Maintenance Plans\MaintenancePlanDatabaseBackup" /set "\Package\Subplan_1.Disable;false"', 
		@flags=0
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
EXEC @ReturnCode = msdb.dbo.sp_update_job @job_id = @jobId, @start_step_id = 1
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
EXEC @ReturnCode = msdb.dbo.sp_add_jobschedule @job_id=@jobId, @name=N'MaintenancePlanDatabaseBackup', 
		@enabled=1, 
		@freq_type=8, 
		@freq_interval=1, 
		@freq_subday_type=1, 
		@freq_subday_interval=0, 
		@freq_relative_interval=0, 
		@freq_recurrence_factor=1, 
		@active_start_date=20240223, 
		@active_end_date=99991231, 
		@active_start_time=0, 
		@active_end_time=235959, 
		@schedule_uid=N'a5bff42c-edbb-4d1a-9454-4c46a71a04b6'
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
EXEC @ReturnCode = msdb.dbo.sp_add_jobserver @job_id = @jobId, @server_name = N'(local)'
IF (@@ERROR <> 0 OR @ReturnCode <> 0) GOTO QuitWithRollback
COMMIT TRANSACTION
GOTO EndSave
QuitWithRollback:
    IF (@@TRANCOUNT > 0) ROLLBACK TRANSACTION
EndSave:
GO
```
Transactional log backup, differential backup, full backup


## Tabeller
```SQL
-- Film tabel
CREATE TABLE Film (
    ID INT PRIMARY KEY,
    Titel VARCHAR(255),
    Instruktør VARCHAR(255),
    Dato DATE,
    Spilletid INT CHECK (Spilletid >= 0 AND Spilletid <= 180),
    GenreID INT,
    CONSTRAINT FK_Genre FOREIGN KEY (GenreID) REFERENCES Genre(ID)
);

-- Genre tabel
CREATE TABLE Genre (
    ID INT PRIMARY KEY,
    GenreNavn VARCHAR(50),
    Beskrivelse VARCHAR(255)
);

-- Skuespiller tabel
CREATE TABLE Skuespiller (
    ID INT PRIMARY KEY,
    Navn VARCHAR(255),
    Portræt VARCHAR(255)
);

-- FilmSkuesp tabel
CREATE TABLE FilmSkuesp (
    FilmID INT,
    SkuespillerID INT,
    PRIMARY KEY (FilmID, SkuespillerID),
    CONSTRAINT FK_FilmSkuesp_Film FOREIGN KEY (FilmID) REFERENCES Film(ID),
    CONSTRAINT FK_FilmSkuesp_Skuespiller FOREIGN KEY (SkuespillerID) REFERENCES Skuespiller(ID)
);
```

## Udtrækning
```csharp
ID,Titel,InstruktÃ¸r,Dato,Spilletid,GenreID
1,Niceville,Tate Taylor,1999-09-15,140,1
2,Svindel pÃ¥ hÃ¸jt plan,Brett Ratner,1998-08-15,115,2
3,LÃ¸vernes konge,Disney,1997-07-12,89,3
4,Venskab med fryns,Ivan Reitman,1996-06-05,110,2
5,TÃ¸mmermÃ¦nd i Thailand,Tood Phillip,1992-04-26,120,2
6,Fast and furious 5,Justin Lin,1990-03-24,130,4
7,Red riding hood,Chatherine Hardwicke,1997-02-20,125,5
8,Ritualet,Mikael HafstrÃ¸m,1994-05-06,108,6
9,Yogi bear,Eric Brevig,1996-05-02,80,3
10,The twilight saga,Bill Condon,1994-03-04,125,1
11,Rejsen til jordens indre,Eric Brevig,1996-02-04,120,4
```
```csharp
FilmID,SkuespillerID
1,1
2,2
3,3
4,1
5,5
6,6
7,7
8,8
9,9
10,10
11,11
```
```csharp
ID,GenreNavn,Beskrivelse
1,ROMANTIK,romantik
2,KOMEDIE,komedie
3,TEGNEFILM,tegnefilm
4,ACTION,action
5,FAMILIE,familie
6,GYSER,gyser
```
```csharp
ID,Navn,Portræt
1,Bryce Howard,BH
2,Ben Stiller,BS
3,En løve,EL
4,Bryce Howard,BH
5,Bradly Cooper,BC
6,Vin Diesel,VD
7,Michael Hogan,MH
8,Rutger Hauer,RH
9,Yogi Bear,YB
10,Kirsten Stewart,KS
11,Anita Briem,AB
```

```SQL
-- 1. Udtræk af Titel og Instruktør på alle Film hvis Instruktør begynder med bogstavet 'B'
SELECT Titel, Instruktør
FROM Film
WHERE Instruktør LIKE 'B%';

-- 2. Udtræk alle Film sammen med deres Genre.
SELECT F.Titel, F.Instruktør, G.GenreNavn
FROM Film F
JOIN Genre G ON F.GenreID = G.ID;

-- 3. Udtræk antallet af Film som varer mere end 120 minutter.
SELECT COUNT(*)
FROM Film
WHERE Spilletid > 120;

-- 4. Udtræk den/de Film, der har det ældste årstal i Dato.
SELECT TOP 1 *
FROM Film
ORDER BY Dato ASC; 
```