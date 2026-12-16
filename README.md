# Database Opgave — Step-by-Step Guide & Learnings

This guide walks through every task from your database assignment emails in chronological order. Because the assignment states **"Use T-SQL in solutions unless otherwise stated"** and **"Some of the tasks will intentionally give you errors"**, each step below includes:
1. **How to do it** (T-SQL scripts and/or GUI steps)
2. **What it achieves**
3. **Key Learnings & Intentional Errors (Traps)** to watch out for

---

## Phase 0: Installation (Already Completed)
- [x] Install SQL Server 2025
- [x] Install Cumulative Updates (CUs) for SQL Server 2025
- [x] Install SQL Server Management Studio (SSMS)

---

## Part 1: `SQL.BACKUP.RESTORE.1`

### Step 1.1 — Create Windows Directories
**Task:** Create `C:\Exo` and `C:\Exo\Database` in Windows.

#### How to do it
In PowerShell / Command Prompt (or File Explorer):
```powershell
New-Item -ItemType Directory -Path "C:\Exo\Database" -Force
```
Or inside T-SQL (using the undocumented extended stored procedure `xp_create_subdir`):
```sql
EXEC master.dbo.xp_create_subdir N'C:\Exo\Database';
```

#### What it achieves
Creates a dedicated folder structure on the OS filesystem where SQL Server will store database data files (`.mdf`), transaction log files (`.ldf`), and backup files (`.bak`, `.trn`).

#### Key Learnings
- The Windows service account running SQL Server (`NT Service\MSSQLSERVER` or `NT Service\SQLSERVERAGENT`) must have **Read/Write NTFS permissions** on `C:\Exo\Database`. Creating the folder via `xp_create_subdir` guarantees that the SQL Server service account already has permission to write there.

---

### Step 1.2 — Change Default SQL Server Backup, Data, and Log Locations
**Task:** In SSMS, change the default SQL Server backup, data, and log location to `C:\Exo\Database`.

#### How to do it
**Option A: Using SSMS (as requested)**
1. In Object Explorer, **right-click the SQL Server instance** (top node) and select **Properties**.
2. Go to the **Database Settings** page on the left menu.
3. Under **Database default locations**, change all three paths (**Data**, **Log**, and **Backup**) to:
   `C:\Exo\Database`
4. Click **OK**.
5. **Restart the SQL Server service** (Right-click the server instance -> **Restart**).

**Option B: Using T-SQL (what SSMS runs under the hood)**
```sql
USE [master];
GO
EXEC xp_instance_regwrite N'HKEY_LOCAL_MACHINE', N'Software\Microsoft\MSSQLServer\MSSQLServer', N'DefaultData', REG_SZ, N'C:\Exo\Database';
EXEC xp_instance_regwrite N'HKEY_LOCAL_MACHINE', N'Software\Microsoft\MSSQLServer\MSSQLServer', N'DefaultLog', REG_SZ, N'C:\Exo\Database';
EXEC xp_instance_regwrite N'HKEY_LOCAL_MACHINE', N'Software\Microsoft\MSSQLServer\MSSQLServer', N'BackupDirectory', REG_SZ, N'C:\Exo\Database';
GO
```

#### What it achieves
Configures the instance so any new `CREATE DATABASE` or `BACKUP DATABASE` statement that does not explicitly specify a file path will automatically place its `.mdf`, `.ldf`, and `.bak` files in `C:\Exo\Database`.

#### Key Learnings & Intentional Traps
- **Trap:** Changing the default **Data** and **Log** paths in SSMS writes to the Windows Registry, but SQL Server **only reads those registry keys on startup**. If you do not **restart the SQL Server service** before Step 1.3, your new dummy database files will still be created in the old `C:\Program Files\Microsoft SQL Server\...\DATA` folder!
- *(Best Practice Note)*: In production, you would put Data (`.mdf`), Log (`.ldf`), and Backups (`.bak`) on **separate physical drives** so a single disk failure doesn't destroy both the live database and its backups, and so sequential log writes don't compete with random data I/O. Putting them in one folder here is strictly for lab simplicity.

---

### Step 1.3 — Create, Verify, Delete, and "Recover" a Dummy Database
**Task:**
1. Create a new dummy user database.
2. Verify physical files in `C:\Exo\Database`.
3. Verify in SSMS Databases.
4. Delete the database.
5. Verify in SSMS Databases.
6. **"Now. Get the dummy database back."**

#### How to do it
```sql
USE [master];
GO

-- 1. Create the dummy database (uses the new default paths automatically)
CREATE DATABASE [DummyDB];
GO

-- 2 & 3. Verify database and its physical file locations via T-SQL
SELECT name AS LogicalName, physical_name AS PhysicalLocation, type_desc AS FileType
FROM sys.master_files
WHERE database_id = DB_ID(N'DummyDB');
GO

-- 4. Delete (drop) the database
DROP DATABASE [DummyDB];
GO

-- 5. Verify it is gone
SELECT name FROM sys.databases WHERE name = N'DummyDB';
GO
```

#### What it achieves
Creates `DummyDB.mdf` (Primary Data File) and `DummyDB_log.ldf` (Transaction Log File) inside `C:\Exo\Database`, and then permanently drops the database.

#### Key Learnings & Intentional Error
- **INTENTIONAL TRAP ("Now. Get the dummy database back."):**
  **You cannot get it back!**
  - When you execute `DROP DATABASE`, SQL Server removes the database metadata from `master` **and immediately deletes the physical `.mdf` and `.ldf` files from Windows disk** (they do *not* go to the Windows Recycle Bin).
  - Because you **never took a backup** of `DummyDB` before dropping it, there is nothing to restore from.
  - **The Lesson:** A database without a backup cannot be recovered if dropped. Always take a full backup before making destructive changes.

---

### Step 1.4 — Download and Restore `AdventureWorksLT2022` and `AdventureWorks2022`
**Task:** Download and restore two databases from official Microsoft locations: `AdventureWorksLT2022` and `AdventureWorks2022`.

#### How to do it
1. **Download the `.bak` files** from Microsoft's official GitHub release page into `C:\Exo\Database`:
   - `AdventureWorks2022.bak`: `https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak`
   - `AdventureWorksLT2022.bak`: `https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksLT2022.bak`

   *(Quick PowerShell download command)*:
   ```powershell
   Invoke-WebRequest -Uri "https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak" -OutFile "C:\Exo\Database\AdventureWorks2022.bak"
   Invoke-WebRequest -Uri "https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksLT2022.bak" -OutFile "C:\Exo\Database\AdventureWorksLT2022.bak"
   ```

2. **Inspect the logical file names inside the backups first** (because the `.bak` files were created on a Microsoft server with an older directory structure like `C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\...`):
   ```sql
   RESTORE FILELISTONLY FROM DISK = N'C:\Exo\Database\AdventureWorksLT2022.bak';
   RESTORE FILELISTONLY FROM DISK = N'C:\Exo\Database\AdventureWorks2022.bak';
   ```

3. **Restore both databases using `WITH MOVE`** so their `.mdf` and `.ldf` files are placed in `C:\Exo\Database`:
   ```sql
   USE [master];
   GO

   -- Restore AdventureWorksLT2022
   RESTORE DATABASE [AdventureWorksLT2022]
   FROM DISK = N'C:\Exo\Database\AdventureWorksLT2022.bak'
   WITH MOVE N'AdventureWorksLT2022_Data' TO N'C:\Exo\Database\AdventureWorksLT2022.mdf',
        MOVE N'AdventureWorksLT2022_Log'  TO N'C:\Exo\Database\AdventureWorksLT2022_log.ldf',
        RECOVERY, STATS = 10;
   GO

   -- Restore AdventureWorks2022
   RESTORE DATABASE [AdventureWorks2022]
   FROM DISK = N'C:\Exo\Database\AdventureWorks2022.bak'
   WITH MOVE N'AdventureWorks2022'     TO N'C:\Exo\Database\AdventureWorks2022.mdf',
        MOVE N'AdventureWorks2022_log' TO N'C:\Exo\Database\AdventureWorks2022_log.ldf',
        RECOVERY, STATS = 10;
   GO
   ```

#### What it achieves
Brings both sample databases online on your SQL Server 2025 instance with their physical files cleanly stored in `C:\Exo\Database`.

#### Key Learnings & Intentional Error
- **Trap:** If you run `RESTORE DATABASE [AdventureWorks2022] FROM DISK = ...` *without* `WITH MOVE`, SQL Server tries to recreate the `.mdf` and `.ldf` files in the exact folder path where Microsoft originally backed them up (`MSSQL16.MSSQLSERVER`). On SQL Server 2025 (`MSSQL17`), that folder does not exist, causing **"Directory lookup for the file failed with the operating system error 3 (The system cannot find the path specified)."**
- Always run `RESTORE FILELISTONLY` first to find the `LogicalName` of the data and log files, then map them to your target directory using `WITH MOVE`.

---

### Step 1.5 — Backup `AdventureWorksLT2022` with `COPY_ONLY`
**Task:** Backup `AdventureWorksLT2022` with the `COPY_ONLY` switch.

#### How to do it
```sql
BACKUP DATABASE [AdventureWorksLT2022]
TO DISK = N'C:\Exo\Database\AdventureWorksLT2022_CopyOnly.bak'
WITH COPY_ONLY, INIT, STATS = 10;
GO
```

#### What it achieves
Creates an independent full backup file (`AdventureWorksLT2022_CopyOnly.bak`) without resetting the differential bitmap or affecting the transaction log backup chain.

#### Key Learnings
- Normally, a Full Backup resets the **differential base** (so the next Differential backup will look for this new Full backup).
- If you just want an ad-hoc backup (e.g., to restore onto a developer/test server) without breaking your scheduled production backup sequence, you must use `WITH COPY_ONLY`.
- Also crucially: **A `COPY_ONLY` full backup cannot act as the starting base for Transaction Log backups** when switching from `SIMPLE` to `FULL` recovery model!

---

### Step 1.6 — Change Recovery Model to `FULL` and Take a Standard Full Backup
**Task:**
1. Change `AdventureWorksLT2022` recovery model to `FULL`.
2. Backup `AdventureWorksLT2022` **without** the `COPY_ONLY` switch.

#### How to do it
```sql
USE [master];
GO

-- 1. Change Recovery Model from SIMPLE to FULL
IF EXISTS (SELECT 1 FROM sys.databases WHERE name = N'AdventureWorksLT2022' AND state_desc = N'ONLINE') ALTER DATABASE [AdventureWorksLT2022]
SET RECOVERY FULL;
GO

-- 2. Take a standard Full Backup (establishes the log chain base!)
BACKUP DATABASE [AdventureWorksLT2022]
TO DISK = N'C:\Exo\Database\AdventureWorksLT2022_Full.bak'
WITH INIT, NAME = N'AdventureWorksLT2022-Full Database Backup', STATS = 10;
GO
```

#### What it achieves
Switches the database out of `SIMPLE` recovery (which auto-truncates the transaction log at every checkpoint and forbids log backups) into `FULL` recovery, and **starts the transaction log chain** by taking a non-`COPY_ONLY` Full backup.

#### Key Learnings & Intentional Error
- By default, `AdventureWorksLT2022` is in the **`SIMPLE` recovery model**.
- When you execute `ALTER DATABASE ... SET RECOVERY FULL`, the database operates in "**pseudo-simple**" mode until you take a regular (non-`COPY_ONLY`) Full backup.
- If you tried to take a Transaction Log backup *right after* changing to `FULL` (relying only on the `COPY_ONLY` backup from Step 1.5), SQL Server would fail with Error 4214:
  > *`BACKUP LOG cannot be performed because there is no current database backup.`*
- Taking the standard Full backup in Step 1.6 establishes the starting **LSN (Log Sequence Number)** for all subsequent `.trn` log backups.

---

### Step 1.7 — Create and Execute a SQL Agent Job for Transaction Log Backups
**Task:**
1. Create a SQL Agent job (no schedule) that backs up the transaction log.
2. Execute the job and verify physical `*.trn` file exists in `C:\Exo\Database`.

#### How to do it
*(Note: Ensure the **SQL Server Agent** service is running in SQL Server Configuration Manager or SSMS first!)*

We design the job step so that every time it runs, it appends a timestamp (`YYYYMMDD_HHMMSS`) to the `.trn` filename. That way, each run creates a distinct `.trn` file in `C:\Exo\Database`.

```sql
USE [msdb];
GO

-- 1. Create the SQL Agent Job (no schedule attached)
EXEC dbo.sp_add_job
    @job_name = N'Backup_Log_AdventureWorksLT2022',
    @enabled = 1,
    @description = N'Backs up the transaction log of AdventureWorksLT2022 to C:\Exo\Database with a timestamp.';

-- 2. Add the T-SQL Step to generate a timestamped .trn file
EXEC dbo.sp_add_jobstep
    @job_name = N'Backup_Log_AdventureWorksLT2022',
    @step_name = N'Run Transaction Log Backup',
    @subsystem = N'TSQL',
    @database_name = N'master',
    @command = N'
DECLARE @FileName NVARCHAR(500);
DECLARE @TimeStamp NVARCHAR(32) = FORMAT(GETDATE(), ''yyyyMMdd_HHmmss'');
SET @FileName = N''C:\Exo\Database\AdventureWorksLT2022_Log_'' + @TimeStamp + N''.trn'';

BACKUP LOG [AdventureWorksLT2022]
TO DISK = @FileName
WITH INIT, NAME = N''AdventureWorksLT2022 Transaction Log Backup'';
';

-- 3. Target the local SQL Server instance
EXEC dbo.sp_add_jobserver
    @job_name = N'Backup_Log_AdventureWorksLT2022',
    @server_name = N'(local)';
GO

-- 4. Execute the job manually
EXEC msdb.dbo.sp_start_job @job_name = N'Backup_Log_AdventureWorksLT2022';
GO
```

Verify the `.trn` file exists via T-SQL:
```sql
EXEC master.dbo.xp_dirtree N'C:\Exo\Database', 1, 1;
```

#### What it achieves
Creates a reusable on-demand SQL Agent job that backs up active transaction log records since the last backup into a `.trn` file and truncates (frees up for reuse) the inactive portion of the `.ldf` file.

#### Key Learnings & Intentional Error
- **Trap 1 (SQL Server Agent Stopped):** By default after a fresh SQL Server installation, the **SQL Server Agent** service is often **Stopped / Manual**. If you try to run `sp_start_job` while SQL Server Agent is stopped, it throws Error 22022: *"SQLServerAgent is not currently running so it cannot be notified of this action."*
- **Trap 2 (`sp_start_job` is Asynchronous):** `EXEC sp_start_job` returns immediately ("Job started successfully") while the backup runs in the background. Wait a few seconds and check **Job Activity Monitor** (or `msdb.dbo.sysjobhistory`) to confirm it succeeded.

---

### Step 1.8 — Create `SalesLT.TableA`, Backup Log, Wait 1 Minute, Create `SalesLT.TableB`, Backup Log
**Task:**
1. Create a new database object (`SalesLT.TableA`) in `AdventureWorksLT2022`.
2. Execute the transaction log backup job.
3. Wait one minute.
4. Create a new database object (`SalesLT.TableB`) in `AdventureWorksLT2022`.
5. Execute the transaction log backup job.

#### How to do it
```sql
USE [AdventureWorksLT2022];
GO

-- 1. Create SalesLT.TableA
CREATE TABLE SalesLT.TableA (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    CreatedAt DATETIME2 DEFAULT SYSDATETIME(),
    Note NVARCHAR(100)
);
INSERT INTO SalesLT.TableA (Note) VALUES (N'TableA created before STOPAT target');
GO

-- 2. Execute Transaction Log Backup Job (#1 after TableA)
EXEC msdb.dbo.sp_start_job @job_name = N'Backup_Log_AdventureWorksLT2022';
GO

-- Wait 5 seconds for the async job to finish, then record our target recovery timestamp!
WAITFOR DELAY '00:00:05';
SELECT CONVERT(VARCHAR(23), GETDATE(), 121) AS [Target_STOPAT_Timestamp_Copy_This];
-- >>> COPY THE TIMESTAMP PRINTED HERE! (e.g. '2026-11-11 14:30:15.000') <<<

-- 3. Wait one minute
WAITFOR DELAY '00:01:00';
GO

-- 4. Create SalesLT.TableB
CREATE TABLE SalesLT.TableB (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    CreatedAt DATETIME2 DEFAULT SYSDATETIME(),
    Note NVARCHAR(100)
);
INSERT INTO SalesLT.TableB (Note) VALUES (N'TableB created AFTER STOPAT target');
GO

-- 5. Execute Transaction Log Backup Job (#2 after TableB)
EXEC msdb.dbo.sp_start_job @job_name = N'Backup_Log_AdventureWorksLT2022';
GO
```

#### What it achieves
Simulates a real-world timeline where a good change (`TableA`) is made at $T_1$, followed 1 minute later by an unwanted or accidental change (`TableB`) at $T_2$, with transaction log backups capturing the exact LSN and timestamp of every single transaction.

#### Key Learnings
- Because `AdventureWorksLT2022` is in the `FULL` recovery model, every `CREATE TABLE` and `INSERT` is fully logged in the transaction log with its exact commit timestamp.
- Waiting 1 minute creates a clean, unmistakable time window between `TableA` and `TableB` that we can target using `STOPAT`.

---

### Step 1.9 — Point-in-Time Restore (`STOPAT`) to Recover `TableA` Without `TableB`
**Task:** Restore the full backup and the `.trn` files including a `STOPAT` command with a timestamp. Overwrite existing database `AdventureWorksLT2022`. Goal is to bring `AdventureWorksLT2022` online so we only see `TableA` but not `TableB`.

#### How to do it
*(Replace the `.trn` filenames and `@StopAtTime` below with the actual filenames in `C:\Exo\Database` and the timestamp you recorded in Step 1.8)*:

```sql
USE [master];
GO

-- Kick out any active connections so we can overwrite the database
IF EXISTS (SELECT 1 FROM sys.databases WHERE name = N'AdventureWorksLT2022' AND state_desc = N'ONLINE') ALTER DATABASE [AdventureWorksLT2022]
SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
GO

-- 1. Restore the FULL backup WITH NORECOVERY and REPLACE
RESTORE DATABASE [AdventureWorksLT2022]
FROM DISK = N'C:\Exo\Database\AdventureWorksLT2022_Full.bak'
WITH REPLACE, NORECOVERY, STATS = 10;
GO

-- 2. Restore the initial test .trn file from Step 1.7 WITH NORECOVERY
RESTORE LOG [AdventureWorksLT2022]
FROM DISK = N'C:\Exo\Database\AdventureWorksLT2022_Log_20261111_102714.trn'
WITH NORECOVERY;
GO

-- 3. Restore the .trn file taken after TableA WITH NORECOVERY
RESTORE LOG [AdventureWorksLT2022]
FROM DISK = N'C:\Exo\Database\AdventureWorksLT2022_Log_20261111_103703.trn'
WITH NORECOVERY;
GO

-- 4. Restore the final .trn file (which contains TableB) WITH STOPAT and RECOVERY!
RESTORE LOG [AdventureWorksLT2022]
FROM DISK = N'C:\Exo\Database\AdventureWorksLT2022_Log_20261111_103851.trn'
WITH STOPAT = N'2026-11-11 10:37:30.000', -- Timestamp between TableA and TableB
     RECOVERY;
GO

-- Bring database back to MULTI_USER mode
IF EXISTS (SELECT 1 FROM sys.databases WHERE name = N'AdventureWorksLT2022' AND state_desc = N'ONLINE') ALTER DATABASE [AdventureWorksLT2022]
SET MULTI_USER;
GO

-- 5. Verify: TableA exists, TableB does NOT exist!
USE [AdventureWorksLT2022];
GO
SELECT name, create_date
FROM sys.tables
WHERE schema_id = SCHEMA_ID(N'SalesLT')
  AND name IN (N'TableA', N'TableB');
GO
```

#### What it achieves
Rolls the database back to the Full backup, replays the transaction log forward in chronological order, and halts replay at the exact second before `SalesLT.TableB` was created—bringing the database online with `TableA` intact and `TableB` gone.

#### Key Learnings & Intentional Errors
- **Trap 1 (Broken Log Chain — Skipping a `.trn` file):** You **must** restore *every* `.trn` file taken after the Full backup in strict chronological order (including the test `.trn` file you created in Step 1.7!). If you skip the first `.trn` file from Step 1.7 and try to apply the two `.trn` files from Step 1.8 directly onto the Full backup, SQL Server will throw Error 4305:
  > *`The log in this backup set begins at LSN ..., which is too recent to apply to the database. An earlier log backup that includes LSN ... can be restored.`*
- **Trap 2 (`WITH NORECOVERY` vs `WITH RECOVERY`):** Every restore step except the very last one **must** use `WITH NORECOVERY` (which leaves the database in the `Restoring...` state so more `.trn` files can be applied). If you accidentally use `WITH RECOVERY` (the default!) on the Full backup or an intermediate `.trn` file, SQL Server rolls back uncommitted transactions and brings the database online immediately—preventing you from applying the next `.trn` file!
- **Trap 3 (Database in Use / Tail-Log Error):** Restoring over an existing online database fails if your SSMS query tab is still connected to `AdventureWorksLT2022` (`Database is in use`) or if you omit `WITH REPLACE` (SQL Server complains that the tail of the log has not been backed up).

---

## Part 2: `SQL.BACKUP.RESTORE.2`

### Step 2.1 — Backup the Four System Databases
**Task:** Backup the four system databases (`master`, `model`, `msdb`, `tempdb`).

#### How to do it
```sql
USE [master];
GO

-- 1. Backup master
BACKUP DATABASE [master]
TO DISK = N'C:\Exo\Database\master_Full.bak'
WITH INIT, STATS = 10;
GO

-- 2. Backup model
BACKUP DATABASE [model]
TO DISK = N'C:\Exo\Database\model_Full.bak'
WITH INIT, STATS = 10;
GO

-- 3. Backup msdb
BACKUP DATABASE [msdb]
TO DISK = N'C:\Exo\Database\msdb_Full.bak'
WITH INIT, STATS = 10;
GO

-- 4. Attempt to backup tempdb (INTENTIONAL ERROR!)
BACKUP DATABASE [tempdb]
TO DISK = N'C:\Exo\Database\tempdb_Full.bak'
WITH INIT;
GO
```

#### What it achieves
Backs up `master` (instance-level logins, linked servers, system configuration, list of databases), `model` (template for all newly created databases), and `msdb` (SQL Server Agent jobs, schedules, backup/restore history).

#### Key Learnings & Intentional Error
- **INTENTIONAL ERROR (`tempdb`):**
  When you try to back up the 4th system database (`tempdb`), SQL Server intentionally fails with **Msg 3147, Level 16**:
  > *`Backup and restore operations are not allowed on database tempdb.`*
- **Why?** `tempdb` only holds temporary tables (`#temp`), table variables, version stores, and internal query worktables (spills/sorts). It is **destroyed and recreated from scratch (copied from `model`) every single time the SQL Server service starts**. Therefore, backing up or restoring `tempdb` makes no sense and is blocked by SQL Server.

---

### Step 2.2 — Create SQL Agent Job Script `"Point-in-time.restore"`
**Task:** Create a SQL Agent job script `"Point-in-time.restore"` that restores a full database backup and dynamically restores all `*.trn` files taken after the full backup. Use parameters for database name, file locations, etc.

#### How to do it
Below is a complete T-SQL script that creates the `"Point-in-time.restore"` SQL Agent job. Inside the job step:
- Variables (`@DatabaseName`, `@BackupFolder`, `@FullBackupFile`, `@StopAt`) parameterize the restore.
- It inspects the Full backup header (`RESTORE HEADERONLY`) to get its `BackupFinishDate` / `LastLSN`.
- It dynamically scans `@BackupFolder` for all `*.trn` files using `sys.dm_os_enumerate_filesystem`, reads each `.trn` header via `RESTORE HEADERONLY`, filters for log backups belonging to `@DatabaseName` taken after the Full backup, and loops through them in strict `FirstLSN` order—applying `WITH NORECOVERY`, and finally bringing the database online with `STOPAT = @StopAt, RECOVERY`.

```sql
USE [msdb];
GO

-- Drop the job if it already exists so this script is re-runnable
IF EXISTS (SELECT 1 FROM msdb.dbo.sysjobs WHERE name = N'Point-in-time.restore')
BEGIN
    EXEC msdb.dbo.sp_delete_job @job_name = N'Point-in-time.restore', @delete_unused_schedule = 1;
END
GO

-- 1. Create the SQL Agent Job
EXEC dbo.sp_add_job
    @job_name = N'Point-in-time.restore',
    @enabled = 1,
    @description = N'Dynamically restores a full backup and all subsequent *.trn files up to a specified @StopAt point in time.';

-- 2. Add the parameterized dynamic restore job step
EXEC dbo.sp_add_jobstep
    @job_name = N'Point-in-time.restore',
    @step_name = N'Dynamic Point-in-Time Restore',
    @subsystem = N'TSQL',
    @database_name = N'master',
    @command = N'
SET NOCOUNT ON;

-- ============================================================================
-- PARAMETERS (Change these as needed)
-- ============================================================================
DECLARE @DatabaseName   SYSNAME       = N''AdventureWorksLT2022'';
DECLARE @BackupFolder   NVARCHAR(260) = N''C:\Exo\Database'';
DECLARE @FullBackupFile NVARCHAR(500) = N''C:\Exo\Database\AdventureWorksLT2022_Full.bak'';
DECLARE @StopAt         DATETIME      = ''2026-11-11 10:37:30.000'';

-- ============================================================================
-- STEP 1: Read Full Backup Header to find its LastLSN
-- ============================================================================
CREATE TABLE #BackupHeader (
    BackupName NVARCHAR(128), BackupDescription NVARCHAR(255), BackupType SMALLINT,
    ExpirationDate DATETIME, Compressed TINYINT, Position SMALLINT, DeviceType TINYINT,
    UserName NVARCHAR(128), ServerName NVARCHAR(128), DatabaseName NVARCHAR(128),
    DatabaseVersion INT, DatabaseCreationDate DATETIME, BackupSize NUMERIC(20,0),
    FirstLSN NUMERIC(25,0), LastLSN NUMERIC(25,0), CheckpointLSN NUMERIC(25,0),
    DatabaseBackupLSN NUMERIC(25,0), BackupStartDate DATETIME, BackupFinishDate DATETIME,
    SortOrder SMALLINT, [CodePage] SMALLINT, UnicodeLocaleId INT, UnicodeComparisonStyle INT,
    CompatibilityLevel TINYINT, SoftwareVendorId INT, SoftwareVersionMajor INT,
    SoftwareVersionMinor INT, SoftwareVersionBuild INT, MachineName NVARCHAR(128),
    Flags INT, BindingID UNIQUEIDENTIFIER, RecoveryForkID UNIQUEIDENTIFIER,
    Collation NVARCHAR(128), FamilyGUID UNIQUEIDENTIFIER, HasBulkLoggedData BIT,
    IsSnapshot BIT, IsReadOnly BIT, IsSingleUser BIT, HasBackupChecksums BIT,
    IsDamaged BIT, BeginsLogChain BIT, HasIncompleteMetaData BIT, IsForceOffline BIT,
    IsCopyOnly BIT, FirstRecoveryForkID UNIQUEIDENTIFIER, ForkPointLSN NUMERIC(25,0),
    RecoveryModel NVARCHAR(60), DifferentialBaseLSN NUMERIC(25,0),
    DifferentialBaseGUID UNIQUEIDENTIFIER, BackupTypeDescription NVARCHAR(60),
    BackupSetGUID UNIQUEIDENTIFIER, CompressedBackupSize BIGINT, Containment TINYINT,
    KeyAlgorithm NVARCHAR(32), EncryptorThumbprint VARBINARY(20), EncryptorType NVARCHAR(32),
    LastValidRestoreTime DATETIME, TimeZone SMALLINT, CompressionAlgorithm NVARCHAR(32)
);

DECLARE @Sql NVARCHAR(MAX);
INSERT INTO #BackupHeader
EXEC (N''RESTORE HEADERONLY FROM DISK = N'''''' + @FullBackupFile + N'''''''');

DECLARE @FullBackupLastLSN NUMERIC(25,0);
SELECT TOP 1 @FullBackupLastLSN = LastLSN FROM #BackupHeader WHERE BackupType = 1;
TRUNCATE TABLE #BackupHeader;

-- ============================================================================
-- STEP 2: Kick users off and Restore the Full Backup WITH NORECOVERY
-- ============================================================================
IF EXISTS (SELECT 1 FROM sys.databases WHERE name = @DatabaseName AND state_desc = N''ONLINE'')
BEGIN
    SET @Sql = N''ALTER DATABASE '' + QUOTENAME(@DatabaseName) + N'' SET SINGLE_USER WITH ROLLBACK IMMEDIATE;'';
    EXEC (@Sql);
END

SET @Sql = N''RESTORE DATABASE '' + QUOTENAME(@DatabaseName) +
           N'' FROM DISK = N'''''' + @FullBackupFile + N'''''''' +
           N'' WITH REPLACE, NORECOVERY;'';
PRINT @Sql;
EXEC (@Sql);

-- ============================================================================
-- STEP 3: Enumerate all *.trn files in @BackupFolder and inspect their LSNs
-- ============================================================================
CREATE TABLE #TrnFiles (
    FullPath NVARCHAR(500),
    FirstLSN NUMERIC(25,0),
    LastLSN  NUMERIC(25,0),
    BackupFinishDate DATETIME
);

DECLARE @CurrentTrn NVARCHAR(500);
DECLARE TrnCursor CURSOR LOCAL FAST_FORWARD FOR
    SELECT full_filesystem_path
    FROM sys.dm_os_enumerate_filesystem(@BackupFolder, N''*.trn'');

OPEN TrnCursor;
FETCH NEXT FROM TrnCursor INTO @CurrentTrn;

WHILE @@FETCH_STATUS = 0
BEGIN
    TRUNCATE TABLE #BackupHeader;
    INSERT INTO #BackupHeader
    EXEC (N''RESTORE HEADERONLY FROM DISK = N'''''' + @CurrentTrn + N'''''''');

    INSERT INTO #TrnFiles (FullPath, FirstLSN, LastLSN, BackupFinishDate)
    SELECT @CurrentTrn, FirstLSN, LastLSN, BackupFinishDate
    FROM #BackupHeader
    WHERE BackupType = 2 -- Transaction Log Backup
      AND DatabaseName = @DatabaseName
      AND LastLSN >= @FullBackupLastLSN;

    FETCH NEXT FROM TrnCursor INTO @CurrentTrn;
END
CLOSE TrnCursor;
DEALLOCATE TrnCursor;

-- ============================================================================
-- STEP 4: Restore each valid *.trn file in strict LSN order with STOPAT
-- ============================================================================
DECLARE @StopAtStr NVARCHAR(30) = CONVERT(NVARCHAR(30), @StopAt, 121);

DECLARE RestoreCursor CURSOR LOCAL FAST_FORWARD FOR
    SELECT FullPath
    FROM #TrnFiles
    ORDER BY FirstLSN ASC;

OPEN RestoreCursor;
FETCH NEXT FROM RestoreCursor INTO @CurrentTrn;

WHILE @@FETCH_STATUS = 0
BEGIN
    SET @Sql = N''RESTORE LOG '' + QUOTENAME(@DatabaseName) +
               N'' FROM DISK = N'''''' + @CurrentTrn + N'''''''' +
               N'' WITH NORECOVERY, STOPAT = N'''''' + @StopAtStr + N'''''''';'';
    PRINT @Sql;
    EXEC (@Sql);

    FETCH NEXT FROM RestoreCursor INTO @CurrentTrn;
END
CLOSE RestoreCursor;
DEALLOCATE RestoreCursor;

-- ============================================================================
-- STEP 5: Bring the database ONLINE (WITH RECOVERY) and set MULTI_USER
-- ============================================================================
SET @Sql = N''RESTORE DATABASE '' + QUOTENAME(@DatabaseName) + N'' WITH RECOVERY;'';
PRINT @Sql;
EXEC (@Sql);

SET @Sql = N''ALTER DATABASE '' + QUOTENAME(@DatabaseName) + N'' SET MULTI_USER;'';
EXEC (@Sql);

DROP TABLE #BackupHeader;
DROP TABLE #TrnFiles;
';

-- 3. Attach job to local server
EXEC dbo.sp_add_jobserver
    @job_name = N'Point-in-time.restore',
    @server_name = N'(local)';
GO
```

#### What it achieves
Automates point-in-time recovery so a DBA doesn't have to manually look up and type 20 different `.trn` filenames during an outage.

#### Key Learnings
- You can pass `WITH NORECOVERY, STOPAT = '...'` to **every** `RESTORE LOG` statement in a loop! If a `.trn` file was taken *before* the `@StopAt` time, SQL Server simply rolls through the entire `.trn` file and waits for the next one. Once it reaches the `.trn` file that spans `@StopAt`, it stops at that exact timestamp, and a final `RESTORE DATABASE [DB] WITH RECOVERY;` brings the database online cleanly.
- Sorting by `FirstLSN` from `RESTORE HEADERONLY` is safer than sorting by filename or OS file modification time because LSNs (Log Sequence Numbers) are how SQL Server internally orders the transaction log chain.

---

## Part 3: `SQL.MISC.1` — Theory & Troubleshooting Questions

### 1. How many SQL Server Instances can be active on the same server?
- **Answer:** Up to **50 instances** on a standalone server (1 Default instance + up to 49 Named instances, or 50 Named instances).
- *(Note: On a Windows Server Failover Cluster (WSFC) using shared Cluster Disks, the limit is **25 instances**, or up to 50 if using SMB file shares).*
- **Learning:** Each instance has its own independent system databases (`master`, `model`, `msdb`, `tempdb`), memory allocation (`max server memory`), and Windows service (`MSSQLSERVER` for the default instance, `MSSQL$<InstanceName>` for named instances).

---

### 2. SQL Server Patching
#### Q: Are Cumulative Updates (CUs) installed and managed per SQL instance?
- **Answer:** **Yes** (with shared components updated machine-wide). When you run a SQL Server Cumulative Update installer on a server with multiple instances, the setup wizard lets you choose which specific SQL Server instance(s) you want to patch, or patch all instances at once. This allows you to patch a Test/Dev instance on a box before patching another instance, though any *shared components* (like Client Tools, Integration Services, or SQL Writer) on that server are updated once for the whole machine.

#### Q: Are security updates included in Cumulative Updates (CUs)?
- **Answer:** **Yes.** Cumulative Updates are *cumulative*—each CU contains all bug fixes, performance improvements, **and all security updates (GDRs)** released since the initial RTM release of that SQL Server version.
- *(Note: Microsoft releases two servicing branches when a security vulnerability is found: a **GDR** branch containing *only* security fixes for conservative environments, and a **CU+GDR** / next **CU** branch containing both cumulative functional fixes and security updates).*

---

### 3. SQL Server Browser Service
#### Q: Describe the purpose of the SQL Server Browser Service.
- **Answer:** The **SQL Server Browser Service** runs as a Windows service listening on **UDP port 1434**. Its purpose is to help clients find **Named Instances** (e.g., `ServerName\SQLEXPRESS` or `ServerName\INST2`). Because named instances typically use **dynamic TCP ports** assigned at startup, a client connecting by instance name doesn't know which TCP port to connect to. The client sends a UDP packet to port 1434 asking *"What port is `INST2` using?"*, and the Browser Service replies with the exact TCP port (or named pipe) for that instance.

#### Q: Can you connect to the local SQL instance without the Browser Service running? Please explain why / why not.
- **Answer:** **Yes, you can!** There are three reasons why:
  1. **Shared Memory Protocol (Local Connections):** When connecting locally on the same machine (e.g., from SSMS installed on the SQL Server box), the client uses the **Shared Memory** network protocol (`lpc:`) by default, which communicates directly in RAM and does not use TCP/IP ports or the Browser Service at all.
  2. **Default Instance Uses Static Port 1433:** Even over TCP/IP, the **Default Instance** (`MSSQLSERVER`) listens on the well-known static **TCP port 1433**. Clients automatically try port 1433 without asking the Browser Service.
  3. **Explicit Port Number for Named Instances:** Even if you have a **Named Instance** over TCP/IP and the Browser Service is stopped, you can still connect if you configure a static port (or look up the current port in SQL Server Configuration Manager / Error Log) and specify the port number explicitly in your connection string using a comma: e.g., `localhost,50123`.

---

### 4. Authentication & Troubleshooting
#### Q: What is the difference between Windows Authentication and SQL Server Authentication?
| Feature | Windows Authentication (Integrated Security) | SQL Server Authentication |
| :--- | :--- | :--- |
| **Where credentials live** | Active Directory (Domain Controller) or Local Windows OS | Stored inside SQL Server's `master` database (`sys.sql_logins`) |
| **How identity is verified** | Windows verifies the user via **Kerberos** or **NTLM** token; SQL Server never sees the password | User sends username & password directly to SQL Server to hash and compare |
| **Security & Policies** | Enforces Active Directory policies (MFA, password rotation, complexity, account lockout, SSO) | Subject only to local Windows password policy if `CHECK_POLICY = ON`; requires Mixed Mode |
| **Best Use Case** | **Recommended default** for all domain-joined users and application service accounts | Legacy applications, non-domain clients (Linux/containers without Kerberos), or third-party tools |

#### Q: A client machine cannot connect to SQL Server. Everyone else is connecting without issues. Describe your troubleshooting approach.
Because **everyone else is connecting without issues**, we immediately know:
- The SQL Server service is **running** and online.
- TCP/IP is enabled on the server, and the server's Windows Firewall is allowing traffic on the SQL port (at least for other clients).

Therefore, the problem is isolated to **this specific client machine, its network path/subnet, or this user's credentials**. Follow this step-by-step troubleshooting approach:

1. **Get the exact error message from the client** (this splits the investigation in half):
   - *Error Type A: "A network-related or instance-specific error occurred (Error 26 / Error 53 / Error 10060)"* -> The client cannot reach SQL Server over the network.
   - *Error Type B: "Login failed for user '...' (Error 18456)"* -> The client reached SQL Server, but SQL Server rejected the login.
2. **If Network Error (Cannot reach server):**
   - **Check typo in Server/Instance Name:** Did the user type the wrong server name, instance name, or port?
   - **Check DNS & Basic Reachability:** Run `ping <ServerName>` and `nslookup <ServerName>` from the client machine. Does it resolve to the right IP address?
   - **Test the TCP Port from the Client:** Run PowerShell on the client:
     `Test-NetConnection -ComputerName <ServerName> -Port 1433`
     If this fails, check if the client is on a different VLAN/subnet (e.g., VPN or Guest Wi-Fi) blocked by a network firewall, or has an outbound rule on the client's local firewall.
   - **Check Client Aliases / Drivers:** Run `cliconfg.exe` (SQL Server Client Network Utility) or check ODBC Data Sources on the client machine to see if a broken SQL Alias or disabled protocol is overriding the connection.
3. **If Authentication Error (`Login failed for user`, Error 18456):**
   - **Check the SQL Server Error Log!** While the client only sees a generic *"Login failed for user 'X'"* message (for security reasons), the **SQL Server Error Log** records the exact **State number** (e.g., `Error: 18456, Severity: 14, State: 8`), which tells you the exact cause:
     - *State 2 / 5:* Login does not exist in SQL Server (User isn't in the AD group or lacks a SQL Login).
     - *State 7:* Login is disabled.
     - *State 8:* Incorrect password.
     - *State 11 / 12:* Valid login, but server access fails / lacks permission.
     - *State 16:* User's **Default Database** is offline, dropped, or the user lacks permission to access it.
   - **Check Active Directory:** Is the user's Windows account locked out or password expired?

#### Q: What is the difference between Authentication and Authorization?
- **Authentication (AuthN) — *"Who are you?"***
  - The process of verifying the **identity** of a user or service attempting to connect to the SQL Server instance.
  - Handled at the **Server Instance level** via a **Login** (`sys.server_principals`), using either Windows Authentication or SQL Server Authentication.
- **Authorization (AuthZ) — *"What are you allowed to do?"***
  - The process of determining which **databases, schemas, tables, views, or commands** an already-authenticated user has permission to access or execute.
  - Handled via **Database Users** (`sys.database_principals`), **Roles** (e.g., `sysadmin`, `db_datareader`, `db_datawriter`), and explicit **`GRANT` / `DENY` / `REVOKE`** permissions.
- **Simple Analogy:** **Authentication** is showing your passport at airport security to prove who you are; **Authorization** is your boarding pass determining which plane and which seat class (Economy vs. First Class) you are allowed to enter.

---

## Part 4: `SQL.MISC.2` (Next Week Preview) — Database Corruption, Integrity & `DBCC CHECKDB`

### 1. Physical vs. Logical Database Integrity
SQL Server stores data in **8 KB pages** organized into **extents** (8 contiguous pages = 64 KB). Corruption happens when hardware (disk controllers, memory bit-flips, storage SAN firmware, or unexpected power loss) damages these 8 KB pages.

| Integrity Type | What It Checks | Examples of Corruption |
| :--- | :--- | :--- |
| **Physical Integrity** | Verifies that the physical 8 KB pages on disk can be read and that their internal page headers, checksums, and allocation bitmaps are intact. | **Torn Page** (only part of an 8 KB page was written before power loss), **Checksum Failure** (page bits flipped on disk so the stored checksum no longer matches the calculated checksum), corrupt allocation maps (**GAM, SGAM, PFS, IAM**). |
| **Logical Integrity** | Verifies that the higher-level relational and index structures across pages make logical sense and match metadata rules. | A **Non-Clustered Index** points to a row in the Clustered Index that does not exist (or has different key values); broken forward/backward page pointers in a B-Tree index; metadata catalog inconsistencies (`sys.objects` vs actual allocations); computed column or data type violations. |

---

### 2. Understanding `DBCC CHECKDB`
`DBCC CHECKDB` (Database Console Command Check Database) is SQL Server's primary tool for detecting both **physical** and **logical** corruption across an entire database.

#### How `DBCC CHECKDB` Works Under the Hood
1. **Creates an Internal Hidden Database Snapshot:** Because a live database is constantly changing while `DBCC CHECKDB` reads it, `DBCC CHECKDB` automatically creates an internal, hidden copy-on-write **Database Snapshot** first so it can scan a transactionally consistent point-in-time view without blocking users.
2. **Runs Three Core Checks in One Command:**
   - `DBCC CHECKALLOC`: Checks disk space allocation structures (GAM, SGAM, PFS, IAM pages).
   - `DBCC CHECKTABLE`: Checks physical and logical integrity of every table and index (clustered, non-clustered, heap, LOB pages).
   - `DBCC CHECKCATALOG`: Checks metadata consistency across system catalog tables.

#### Essential `DBCC CHECKDB` Commands
```sql
-- 1. Standard full integrity check (Suppresses thousands of "OK" informational lines; shows only errors)
DBCC CHECKDB (N'AdventureWorks2022') WITH NO_INFOMSGS, ALL_ERRORMSGS;
GO

-- 2. Lightweight Physical-Only check (Faster for very large databases on weekday nights; skips deep logical index checks)
DBCC CHECKDB (N'AdventureWorks2022') WITH PHYSICAL_ONLY, NO_INFOMSGS, ALL_ERRORMSGS;
GO

-- 3. Extended Logical Checks (Checks indexed views, XML indexes, spatial indexes - slower)
DBCC CHECKDB (N'AdventureWorks2022') WITH EXTENDED_LOGICAL_CHECKS, NO_INFOMSGS, ALL_ERRORMSGS;
GO
```

#### How to Recover from Corruption (Repair vs. Restore)
When `DBCC CHECKDB` finds corruption, its output will state the **minimum repair level** required:

1. **Always Prefer Restoring from a Clean Backup (or Page-Level Restore)!**
   - If you have a valid Full backup and unbroken Transaction Log (`.trn`) chain (like you practiced in `SQL.BACKUP.RESTORE.1`!), you can restore the database—or even restore just the single damaged 8 KB page (`RESTORE DATABASE ... PAGE = '1:245'`)—with **zero data loss**.
2. **`REPAIR_REBUILD` (Safe — No Data Loss):**
   - Used when corruption only exists in a **Non-Clustered Index** (e.g., logical index mismatch) while the base table (Clustered Index / Heap) is still 100% intact. SQL Server simply rebuilds the damaged index from the intact base data.
   *(Tip: Often you can just `ALTER INDEX ... REBUILD` or `DROP` and `CREATE` the non-clustered index online without putting the database in `SINGLE_USER` mode!)*
3. **`REPAIR_ALLOW_DATA_LOSS` (Last Resort Only!):**
   - Used when a **Clustered Index or Heap data page** is physically destroyed and **you have no valid backup**.
   - What it actually does: It **deletes (deallocates) the corrupted 8 KB page(s)** and fixes the page pointers around the missing hole so the database can function again. **Any rows on that page are permanently deleted**, and foreign key constraints may be left broken (which is why you must run `DBCC CHECKCONSTRAINTS` afterward).
   - Requires the database to be in `SINGLE_USER` mode:
     ```sql
     ALTER DATABASE [CorruptDB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
     DBCC CHECKDB (N'CorruptDB', REPAIR_ALLOW_DATA_LOSS) WITH NO_INFOMSGS, ALL_ERRORMSGS;
     ALTER DATABASE [CorruptDB] SET MULTI_USER;
     ```

---

## Part 4A: `2020.Q.RESTORE.CHECKDB.Database.Integrity.Corruption3`

### Step 4A.1 — Copy and Restore `Corruption3.bak`
**Task:** Restore `Corruption3` from `Corruption3.bak` if it doesn't exist.

#### How to do it
1. **Copy `Corruption3.bak` to `C:\Exo\Database`** (so the SQL Server service account `NT Service\MSSQL$EXO` can read it):
   ```powershell
   Copy-Item "C:\Users\Gustav Fausing\Database-Opgave\Corruption3.bak" "C:\Exo\Database\Corruption3.bak"
   ```

2. **Inspect the logical file names inside `Corruption3.bak` first** (`RESTORE FILELISTONLY`):
   ```sql
   USE [master];
   GO

   RESTORE FILELISTONLY
   FROM DISK = N'C:\Exo\Database\Corruption3.bak';
   GO
   ```
   *(Notice the logical names inside the backup are **`SalesDBData`** and **`SalesDBLog`**, NOT `Corruption3`!)*

3. **Restore `Corruption3` using `WITH MOVE`:**
   ```sql
   IF DB_ID(N'Corruption3') IS NULL
   BEGIN
       RESTORE DATABASE [Corruption3]
       FROM DISK = N'C:\Exo\Database\Corruption3.bak'
       WITH MOVE N'SalesDBData' TO N'C:\Exo\Database\Corruption3.mdf',
            MOVE N'SalesDBLog'  TO N'C:\Exo\Database\Corruption3_log.ldf',
            RECOVERY, STATS = 10;
   END
   GO
   ```

#### What it achieves
Restores the `Corruption3` database onto your SQL Server instance (`EXOPI-908\EXO`) with its `.mdf` and `.ldf` files stored cleanly in `C:\Exo\Database`.

#### Key Learnings & Intentional Traps
- **Trap 1 (NTFS Permissions on User Profile Folder):** If you run `RESTORE FILELISTONLY` or `RESTORE DATABASE` directly against `C:\Users\Gustav Fausing\Database-Opgave\Corruption3.bak`, SQL Server fails with **`Msg 3201: Operating system error 5(Access is denied.)`** because `NT Service\MSSQL$EXO` does not have NTFS read permission inside your personal user profile folder. Always move/copy `.bak` files into `C:\Exo\Database` first.
- **Trap 2 (Unexpected Logical File Names):** Guessing `MOVE N'Corruption3'` fails because the backup's internal logical names are `SalesDBData` and `SalesDBLog`. Always run `RESTORE FILELISTONLY` first!

---

### Step 4A.2 — Run `DBCC CHECKDB` on `Corruption3`
**Task:** Run `DBCC CHECKDB (Corruption3) WITH NO_INFOMSGS, ALL_ERRORMSGS;` in SSMS and inspect the consistency errors.

#### How to do it
```sql
DBCC CHECKDB (N'Corruption3')
WITH NO_INFOMSGS, ALL_ERRORMSGS;
GO
```

**Observed Output Summary:**
```text
Msg 8951, Level 16, State 1, ...
Table error: table 'Customers' (ID 453576654). Data row does not have a matching index row in the index 'CustomerName' (ID 2). Possible missing or invalid keys for the index row matching:
Msg 8955, Level 16, State 1, ...
Data row (1:45:28) identified by (CustomerID = 29) with index values 'LastName = 'Adams' and CustomerID = 29'.
...
Msg 8952, Level 16, State 1, ...
Table error: table 'Customers' (ID 453576654). Index row in index 'CustomerName' (ID 2) does not match any data row. Possible extra or invalid keys for:
Msg 8956, Level 16, State 1, ...
Index row (1:24480:20) with values (LastName = 'Adams' and CustomerID = 2078) pointing to the data row identified by (CustomerID = 2078).
...
CHECKDB found 0 allocation errors and 26 consistency errors in table 'Customers' (object ID 453576654).
CHECKDB found 0 allocation errors and 26 consistency errors in database 'Corruption3'.
repair_rebuild is the minimum repair level for the errors found by DBCC CHECKDB (Corruption3).
```

#### What it achieves
Identifies the exact object, index, error count, and minimum safe repair level required.

---

### Step 4A.3 — Assignment Questions & Solutions (`Corruption3`)

1. **Where does SQL Server save the output produced by `CHECKDB`?**
   - **Primary / Detailed Output:** Returned directly to the **calling client session** (the SSMS **Messages** tab, `sqlcmd` stdout, or a SQL Agent job step's output file if configured). SQL Server does **not** automatically save the full `DBCC CHECKDB` row-by-row output into a permanent system table.
   - **Summary Log:** SQL Server writes a **summary entry** (e.g., `DBCC CHECKDB (Corruption3) executed by ... found 26 errors and repaired 0 errors`) to the **SQL Server Error Log (`ERRORLOG`)** and the **Windows Application Event Log**.
   - *(Tip)*: If you want to persist detailed results in SQL Server, run `DBCC CHECKDB (N'Corruption3') WITH TABLERESULTS, NO_INFOMSGS, ALL_ERRORMSGS;` and `INSERT` the result set into a custom audit table.

2. **Is the `Corruption3` database usable?**
   - **Yes, technically it is `ONLINE` and accessible**, because the corruption is isolated inside a single **non-clustered index (`CustomerName`)** on `dbo.Customers`, while the base data pages (`CustomerPK` clustered index) and allocation maps are intact.
   - Queries that do not touch `dbo.Customers`—or queries that read `dbo.Customers` via the clustered index `CustomerPK`—will succeed normally. However, queries that use the `CustomerName` non-clustered index may fail or silently return wrong results.

3. **If you query the database, can you trust your query results?**
   - **No!** Because `CustomerName` has **26 out-of-sync index rows**:
     - Queries filtering or sorting by `LastName` that choose an Index Seek/Scan on `CustomerName` can **miss valid rows** (`Msg 8951` — row exists in the table, missing from index) or **return phantom/wrong matches** (`Msg 8952` — index entry points to a non-matching row).
     - Depending on which execution plan the Query Optimizer picks (Clustered Index Scan vs. Non-Clustered Index Seek), the *same logical query* can return **different row counts and different data**. Therefore, results **cannot be trusted** until repaired.

4. **What is wrong with the database?**
   - There are **0 allocation errors** and **26 logical consistency errors** in table **`dbo.Customers`** (`object ID 453576654`), specifically inside the **non-clustered index `CustomerName` (`index ID 2`)** on column `LastName` (which includes clustered key `CustomerID`):
     - **Missing index rows (`Msg 8951 / 8955`):** Data rows exist in the clustered index `CustomerPK` that are missing from `CustomerName`.
     - **Extra/invalid index rows (`Msg 8952 / 8956`):** Entries exist in `CustomerName` that do not match any valid row in `CustomerPK`.
   - Because the underlying table data (`CustomerPK`) is healthy, `DBCC CHECKDB` reports **`repair_rebuild is the minimum repair level`** (meaning **0 data loss**).

5. **T-SQL to solve the consistency errors (and verify 0 errors):**

   First, inspect the indexes on `dbo.Customers`:
   ```sql
   USE [Corruption3];
   GO
   EXEC sp_helpindex N'dbo.Customers';
   GO
   ```
   *(Shows `CustomerPK` [clustered, unique, PK on `CustomerID`] and `CustomerName` [nonclustered on `LastName`].)*

   **Option A (Recommended — Online / No `SINGLE_USER` Downtime): `DISABLE` then `REBUILD` the index**
   ```sql
   USE [Corruption3];
   GO

   -- 1. Disable the corrupted non-clustered index first (CRITICAL!)
   ALTER INDEX [CustomerName] ON [dbo].[Customers] DISABLE;
   GO

   -- 2. Rebuild it from the intact clustered index (CustomerPK)
   ALTER INDEX [CustomerName] ON [dbo].[Customers] REBUILD;
   GO

   -- 3. Verify 0 errors
   DBCC CHECKDB (N'Corruption3') WITH NO_INFOMSGS, ALL_ERRORMSGS;
   GO
   ```

   **Option B (Alternative Online Method): `DROP` and `CREATE` the non-clustered index**
   ```sql
   USE [Corruption3];
   GO

   DROP INDEX [CustomerName] ON [dbo].[Customers];
   GO

   CREATE NONCLUSTERED INDEX [CustomerName]
       ON [dbo].[Customers] ([LastName] ASC);
   GO

   DBCC CHECKDB (N'Corruption3') WITH NO_INFOMSGS, ALL_ERRORMSGS;
   GO
   ```

   **Option C (Using `DBCC CHECKDB ... REPAIR_REBUILD` — Requires `SINGLE_USER` downtime)**
   ```sql
   USE [master];
   GO

   ALTER DATABASE [Corruption3] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
   GO

   DBCC CHECKDB (N'Corruption3', REPAIR_REBUILD)
   WITH NO_INFOMSGS, ALL_ERRORMSGS;
   GO

   ALTER DATABASE [Corruption3] SET MULTI_USER;
   GO

   DBCC CHECKDB (N'Corruption3') WITH NO_INFOMSGS, ALL_ERRORMSGS;
   GO
   ```

#### Key Learnings & Intentional Traps
- **INTENTIONAL TRAP (`ALTER INDEX ... REBUILD` Alone Does NOT Fix It!):**
  If you run `ALTER INDEX [CustomerName] ON [dbo].[Customers] REBUILD;` *without* disabling or dropping it first, **SQL Server scans the existing corrupted non-clustered index itself** to build the new index pages—carrying all **26 consistency errors** right into the rebuilt index! You **must** run `DISABLE` + `REBUILD` (forcing SQL Server to scan the healthy `CustomerPK` clustered index), `DROP` + `CREATE`, or `REPAIR_REBUILD`.

---

## Part 4B: `Corruption4` — Power Failure Simulation (No Backup Files!)

**Context:** Power failure simulation. You are given only `Corruption4.mdf` and `Corruption4_log.ldf` and have **no database backup files (`.bak`)**. Your goal is to bring `Corruption4` back `ONLINE` so `DBCC CHECKDB` runs with **0 errors**.

---

### Step 4B.1 — Copy Files to `C:\Exo\Database` and Fix NTFS Permissions
**Task:** Place `Corruption4.mdf` and `Corruption4_log.ldf` in `C:\Exo\Database` with proper NTFS permissions so SQL Server can attach them.

#### How to do it
In PowerShell (keep a clean copy of the original files in `Database-Opgave` in case you want to practice again):
```powershell
Copy-Item "C:\Users\Gustav Fausing\Database-Opgave\Corruption4.mdf" "C:\Exo\Database\Corruption4.mdf"
Copy-Item "C:\Users\Gustav Fausing\Database-Opgave\Corruption4_log.ldf" "C:\Exo\Database\Corruption4_log.ldf"

# Remove Mark-of-the-Web (if downloaded) and grant Full Control to SQL Server + your user
Unblock-File "C:\Exo\Database\Corruption4.mdf", "C:\Exo\Database\Corruption4_log.ldf"
icacls "C:\Exo\Database\Corruption4.mdf"     /grant "NT SERVICE\MSSQL`$EXO:F" "$($env:USERNAME):F"
icacls "C:\Exo\Database\Corruption4_log.ldf" /grant "NT SERVICE\MSSQL`$EXO:F" "$($env:USERNAME):F"
```

#### What it achieves
Places the files in your SQL directory and gives both the SQL Server service account (`NT SERVICE\MSSQL$EXO`) and your Windows user account explicit Full Control.

#### Key Learnings & Intentional Trap
- **Trap (`Msg 5120: Operating system error 5 (Access is denied.)`):** Unlike `RESTORE DATABASE` (where SQL Server creates fresh `.mdf`/`.ldf` files it owns), `CREATE DATABASE ... FOR ATTACH` opens *existing* files you copied manually. If `NT SERVICE\MSSQL$EXO` and your attaching Windows user lack Full Control (e.g., because `BUILTIN\Users` only has Read & Execute on `C:\Exo\Database` and UAC strips `BUILTIN\Administrators`), attaching fails with `Access is denied`.

---

### Step 4B.2 — Attempt Normal Attach & Rebuild-Log Attach (Observe the Failures)
**Task:** Test why standard attach methods fail on a power-failure-damaged database.

#### How to do it
1. **Inspect internal file metadata first (read-only):**
   ```sql
   DBCC CHECKPRIMARYFILE (N'C:\Exo\Database\Corruption4.mdf', 3);
   GO
   ```
   *(Confirms logical names `Corruption4` and `Corruption4_log`.)*

2. **Attempt #1: Standard `FOR ATTACH`:**
   ```sql
   USE [master];
   GO

   CREATE DATABASE [Corruption4]
   ON (FILENAME = N'C:\Exo\Database\Corruption4.mdf'),
      (FILENAME = N'C:\Exo\Database\Corruption4_log.ldf')
   FOR ATTACH;
   GO
   ```
   **Observed Error:**
   ```text
   Msg 824, Level 24, State 6, ...
   SQL Server detected a logical consistency-based I/O error: incorrect checksum (expected: 0x0b407bbf; actual: 0xf4bf8440). It occurred during a read of page (0:0) in database ID 0 at offset 0000000000000000 in file 'C:\Exo\Database\Corruption4_log.ldf'.
   ```
   *(The header page `(0:0)` of `Corruption4_log.ldf` is corrupted!)*

3. **Attempt #2: Attach without the corrupted `.ldf` using `FOR ATTACH_REBUILD_LOG`:**
   ```sql
   CREATE DATABASE [Corruption4]
   ON (FILENAME = N'C:\Exo\Database\Corruption4.mdf')
   FOR ATTACH_REBUILD_LOG;
   GO
   ```
   **Observed Error:**
   ```text
   Msg 1813, Level 16, State 2, ...
   File activation failure. The physical file name "C:\Exo\Database\Corruption4_log.ldf" may be incorrect.
   The log cannot be rebuilt because there were open transactions/users when the database was shutdown, no checkpoint occurred to the database, or the database was read-only.
   ```

#### What it achieves
Diagnoses the exact root cause: the `.ldf` file header is corrupt (`Msg 824`), **and** because the database suffered an unclean shutdown (simulated power failure with open transactions), SQL Server refuses to simply attach and rebuild the log (`Msg 1813`).

---

### Step 4B.3 — Perform the DBA "Hack-Attach" + `EMERGENCY` Mode Recovery
**Task:** Register `Corruption4.mdf` inside SQL Server's system catalogs using a temporary dummy database, switch to `EMERGENCY` mode, rebuild the log, and repair all corruption.

#### How to do it
```sql
USE [master];
GO

-- 1. Create a dummy database with the exact same name & logical file layout
CREATE DATABASE [Corruption4]
ON (NAME = N'Corruption4',     FILENAME = N'C:\Exo\Database\Corruption4_dummy.mdf')
LOG ON (NAME = N'Corruption4_log', FILENAME = N'C:\Exo\Database\Corruption4_dummy_log.ldf');
GO

-- 2. Take the dummy database OFFLINE so SQL Server releases its file handles
ALTER DATABASE [Corruption4] SET OFFLINE WITH ROLLBACK IMMEDIATE;
GO

-- 3. Point [Corruption4] in master's catalog to the REAL Corruption4.mdf and a fresh log filename
ALTER DATABASE [Corruption4]
MODIFY FILE (NAME = N'Corruption4',     FILENAME = N'C:\Exo\Database\Corruption4.mdf');
GO
ALTER DATABASE [Corruption4]
MODIFY FILE (NAME = N'Corruption4_log', FILENAME = N'C:\Exo\Database\Corruption4_rebuilt_log.ldf');
GO

-- 4. Attempt SET ONLINE (Expected to fail because the log does not exist/cannot be rebuilt cleanly)
ALTER DATABASE [Corruption4] SET ONLINE;
GO

-- 5. Put the database into EMERGENCY mode (read-only bypass that ignores the missing/corrupt log)
ALTER DATABASE [Corruption4] SET EMERGENCY;
GO
```

*(Note: If the `MODIFY FILE` log path matches an existing file like `C:\Exo\Database\Corruption4_log.ldf` that lacks `NT SERVICE\MSSQL$EXO:(F)`, rename the damaged log file to `Corruption4_log.ldf.corrupt` before running `REPAIR_ALLOW_DATA_LOSS`. You can also delete unused `Corruption4_dummy.*` files later.)*

#### What it achieves
Tricks SQL Server into attaching `Corruption4.mdf` into `sys.databases` and brings it into **`EMERGENCY`** state (`MULTI_USER`, read-only) so `DBCC CHECKDB` can inspect and repair it.

---

### Step 4B.4 — Diagnose, Rebuild the Log, and Repair `Corruption4`
**Task:** Run `DBCC CHECKDB`, repair the database, bring it `ONLINE` in `MULTI_USER` mode, and confirm `CHECKDB` reports **0 errors**.

#### How to do it
```sql
USE [master];
GO

-- 1. Check what corruption exists inside Corruption4.mdf while in EMERGENCY mode
DBCC CHECKDB (N'Corruption4') WITH NO_INFOMSGS, ALL_ERRORMSGS;
GO
```
**Observed Output:**
```text
Msg 8951, Level 16, State 1, ...
Table error: table 'sys.sysiscols' (ID 55). Data row does not have a matching index row in the index 'nc1' (ID 2).
...
CHECKDB found 0 allocation errors and 1 consistency errors in table 'sys.sysiscols' (object ID 55).
CHECKDB found 0 allocation errors and 1 consistency errors in database 'Corruption4'.
repair_rebuild is the minimum repair level for the errors found by DBCC CHECKDB (Corruption4).
```

Now run the repair and return the database to `ONLINE` / `MULTI_USER`:
```sql
-- 2. Switch to SINGLE_USER (required for DBCC repair)
ALTER DATABASE [Corruption4] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
GO

-- 3. Rebuild the missing transaction log AND fix the sys.sysiscols index error
DBCC CHECKDB (N'Corruption4', REPAIR_ALLOW_DATA_LOSS)
WITH NO_INFOMSGS, ALL_ERRORMSGS;
GO

-- 4. Return database to normal MULTI_USER access
ALTER DATABASE [Corruption4] SET MULTI_USER;
GO

-- 5. Verify database state and confirm 0 CHECKDB errors
SELECT name, state_desc, user_access_desc
FROM sys.databases
WHERE name = N'Corruption4';
GO

DBCC CHECKDB (N'Corruption4') WITH NO_INFOMSGS, ALL_ERRORMSGS;
GO

-- 6. (Recommended) Check foreign-key constraint integrity after REPAIR_ALLOW_DATA_LOSS
USE [Corruption4];
GO
DBCC CHECKCONSTRAINTS WITH ALL_CONSTRAINTS;
GO
```

#### What it achieves
- Creates the brand-new transaction log, resolving the broken `.ldf` from the power failure.
- Rebuilds the corrupted non-clustered index `nc1` on system catalog table `sys.sysiscols` (`CHECKDB fixed 0 allocation errors and 1 consistency errors`).
- Brings `[Corruption4]` back to **`ONLINE` / `MULTI_USER`** so `DBCC CHECKDB` runs cleanly with **0 errors**.

#### Key Learnings & Intentional Traps
- **INTENTIONAL TRAP (`REPAIR_REBUILD` Fails in `EMERGENCY` Mode!):**
  Even though `DBCC CHECKDB` prints `repair_rebuild is the minimum repair level` for the `sys.sysiscols` error, running `DBCC CHECKDB (N'Corruption4', REPAIR_REBUILD)` while in `EMERGENCY` mode fails with:
  > **`Msg 7901: The repair statement was not processed. This level of repair is not supported when the database is in emergency mode.`**
  Why? Because rebuilding a missing/corrupt transaction log breaks transactional ACID guarantees for any uncommitted transactions at the time of the power failure, so SQL Server **requires `REPAIR_ALLOW_DATA_LOSS`** to rebuild the log!
- **Post-Recovery Best Practice:** Immediately take a **new Full Backup** (`BACKUP DATABASE [Corruption4] ...`) after using `REPAIR_ALLOW_DATA_LOSS`, because any previous backup/log chain is permanently broken (`Warning: The log for database 'Corruption4' has been rebuilt. Transactional consistency has been lost.`).

---

## Part 5: `MS SQL Server DatabaseMail Configuration` (`DatabaseMail.papercut.SMTP` + Agent Mail)

Before SQL Server Agent jobs can send email alerts in Part 6, you need a working local SMTP server, Database Mail configured on your SQL Server instance, and SQL Server Agent linked to that Database Mail profile.

### Step 5.1 — Install Papercut SMTP, Configure Firewall & Verify in PowerShell
**Task:**
1. Install a local SMTP server (**Papercut SMTP**).
2. On the Windows Firewall prompt, **only allow Private networks** for Papercut SMTP.
3. Verify SMTP mail delivery using PowerShell (`Send-MailMessage`).

#### How to do it
1. **Download and install Papercut SMTP:**
   - Website: `https://www.papercut-smtp.com/`
   - Direct installer: `https://github.com/ChangemakerStudios/Papercut-SMTP/releases/latest/download/PapercutSMTP-win-x64-stable-Setup.exe`
   ```powershell
   $InstallerPath = "$env:TEMP\PapercutSMTP-win-x64-stable-Setup.exe"
   Invoke-WebRequest -Uri "https://github.com/ChangemakerStudios/Papercut-SMTP/releases/latest/download/PapercutSMTP-win-x64-stable-Setup.exe" -OutFile $InstallerPath
   Start-Process -FilePath $InstallerPath -Wait
   ```
2. **Launch Papercut SMTP & Configure Windows Firewall:**
   - When Windows Defender Firewall prompts on first launch:
     - **Check** `Private networks, such as my home or work network`
     - **Uncheck** `Public networks, such as those in airports and coffee shops`
   - Confirm Papercut is listening on `127.0.0.1:25` (default) and verify in PowerShell that no `Public` inbound allow rule exists:
     ```powershell
     Get-NetFirewallApplicationFilter -Program "*Papercut*" |
         Get-NetFirewallRule |
         Select-Object DisplayName, Enabled, Direction, Action, Profile
     ```
3. **Verify SMTP functionality in PowerShell:**
   ```powershell
   Send-MailMessage -SmtpServer localhost -Port 25 -From "test@local" -To "anyone@anywhere.example" -Subject "Hello from Papercut!" -Body "It works!"
   ```
   Open the **Papercut SMTP** window and confirm `"Hello from Papercut!"` appears in the inbox.

#### What it achieves
Provides a safe, zero-cost local SMTP sink on port `25` that catches every email sent by PowerShell and SQL Server Database Mail without needing external internet relay credentials or spamming real inboxes.

#### Key Learnings
- Restricting Papercut to **Private networks** prevents machines on untrusted Public networks (e.g., café/campus Wi-Fi) from connecting to your local port `25` SMTP listener.
- PowerShell's `Send-MailMessage` prints a deprecation warning in newer .NET versions, which is harmless for a local lab test (production scripts should use `MailKit` or authenticated APIs).

---

### Step 5.2 — Configure SQL Server Database Mail & SQL Agent Mail (T-SQL)
**Task:** Configure SQL Server Database Mail, link it to SQL Server Agent, create a DBA Operator, and verify mail delivery (`test@local.local` and formatted HTML email) through Papercut SMTP.

*(Aligned with your existing `Papercut_Local_Account` and `Papercut_Local_Profile` from Nov 13—safe and idempotent to re-run!)*

#### How to do it
**Option A: Using T-SQL (Recommended)**
```sql
USE [master];
GO

-- 1. Enable Database Mail Extended Stored Procedures
EXEC sp_configure N'show advanced options', 1;
RECONFIGURE;
EXEC sp_configure N'Database Mail XPs', 1;
RECONFIGURE;
GO

-- 2. Ensure Service Broker is enabled in msdb (required for Database Mail queue)
IF EXISTS (SELECT 1 FROM sys.databases WHERE name = N'msdb' AND is_broker_enabled = 0)
BEGIN
    ALTER DATABASE [msdb] SET ENABLE_BROKER WITH ROLLBACK IMMEDIATE;
END
GO

USE [msdb];
GO

-- 3. Ensure a Database Mail Account exists pointing to local Papercut SMTP (port 25)
IF NOT EXISTS (SELECT 1 FROM msdb.dbo.sysmail_account WHERE name = N'Papercut_Local_Account')
BEGIN
    EXEC msdb.dbo.sysmail_add_account_sp
        @account_name            = N'Papercut_Local_Account',
        @description             = N'Local Papercut SMTP server account for lab testing',
        @email_address           = N'sqlserver@local.local',
        @display_name            = N'SQL Server Alerting (EXO)',
        @replyto_address         = N'sqlserver@local.local',
        @mailserver_name         = N'127.0.0.1',
        @port                    = 25,
        @use_default_credentials = 0,
        @enable_ssl              = 0;
END
GO

-- 4. Ensure the Database Mail Profile exists
IF NOT EXISTS (SELECT 1 FROM msdb.dbo.sysmail_profile WHERE name = N'Papercut_Local_Profile')
BEGIN
    EXEC msdb.dbo.sysmail_add_profile_sp
        @profile_name = N'Papercut_Local_Profile',
        @description  = N'Profile for SQL Server DBA alerts and notifications via local Papercut SMTP.';
END
GO

-- 5. Link the Account to the Profile (sequence_number = 1)
IF NOT EXISTS (
    SELECT 1
    FROM msdb.dbo.sysmail_profileaccount pa
    JOIN msdb.dbo.sysmail_profile p ON pa.profile_id = p.profile_id
    JOIN msdb.dbo.sysmail_account a ON pa.account_id = a.account_id
    WHERE p.name = N'Papercut_Local_Profile'
      AND a.name = N'Papercut_Local_Account'
)
BEGIN
    EXEC msdb.dbo.sysmail_add_profileaccount_sp
        @profile_name    = N'Papercut_Local_Profile',
        @account_name    = N'Papercut_Local_Account',
        @sequence_number = 1;
END
GO

-- 6. Grant public access & set as default only if no public default profile already exists
IF NOT EXISTS (
    SELECT 1
    FROM msdb.dbo.sysmail_principalprofile pp
    JOIN msdb.dbo.sysmail_profile p ON pp.profile_id = p.profile_id
    WHERE p.name = N'Papercut_Local_Profile'
      AND pp.principal_sid = 0x00
)
BEGIN
    DECLARE @HasDefault BIT = CASE
        WHEN EXISTS (SELECT 1 FROM msdb.dbo.sysmail_principalprofile WHERE principal_sid = 0x00 AND is_default = 1)
            THEN 0
        ELSE 1
    END;

    EXEC msdb.dbo.sysmail_add_principalprofile_sp
        @profile_name   = N'Papercut_Local_Profile',
        @principal_name = N'public',
        @is_default     = @HasDefault;
END
GO

-- 7. Configure SQL Server Agent to use Database Mail & create a DBA Operator
EXEC msdb.dbo.sp_set_sqlagent_properties
    @email_save_in_sent_folder = 1,
    @databasemail_profile      = N'Papercut_Local_Profile',
    @use_databasemail          = 1;
GO

IF NOT EXISTS (SELECT 1 FROM msdb.dbo.sysoperators WHERE name = N'DBA_Admin')
BEGIN
    EXEC msdb.dbo.sp_add_operator
        @name          = N'DBA_Admin',
        @enabled       = 1,
        @email_address = N'dba@anywhere.example';
END
GO

-- 8. Test Database Mail with a formatted HTML email (to test@local.local)
EXEC msdb.dbo.sp_send_dbmail
    @profile_name = N'Papercut_Local_Profile',
    @recipients   = N'test@local.local',
    @subject      = N'SQL Server Database Mail & Agent Test',
    @body         = N'<h3>Database Mail is working!</h3><p>Sent from <b>SQL Server (EXOPI-908\EXO)</b> to Papercut SMTP.</p>',
    @body_format  = N'HTML';
GO

-- 9. Verify delivery status in msdb (wait a few seconds for Service Broker queue)
WAITFOR DELAY '00:00:05';
SELECT TOP (5) mailitem_id, recipients, subject, sent_status, sent_date
FROM msdb.dbo.sysmail_allitems
ORDER BY mailitem_id DESC;

SELECT TOP (10) log_date, event_type, description
FROM msdb.dbo.sysmail_event_log
ORDER BY log_id DESC;
GO
```

*(Note: After setting `@use_databasemail = 1` on SQL Server Agent, **restart the SQL Server Agent service** — `SQLAgent$EXO` on `EXOPI-908\EXO` — e.g. `Restart-Service 'SQLAgent$EXO'` in an elevated PowerShell window or via SSMS Object Explorer -> Right-click **SQL Server Agent** -> **Restart**, so Agent picks up the new mail profile for job-level notifications.)*

**Option B: Using SSMS GUI (Alternative)**
1. In Object Explorer, expand **Management** $\rightarrow$ right-click **Database Mail** $\rightarrow$ **Configure Database Mail**.
2. Select **Set up Database Mail by performing the following tasks** $\rightarrow$ **Next**.
3. If prompted that the Database Mail feature is not available, click **Yes** to enable it.
4. Enter Profile name **`Papercut_Local_Profile`** $\rightarrow$ click **Add...** to create a new SMTP Account:
   - Account name: `Papercut_Local_Account`
   - E-mail address: `sqlserver@local.local`
   - Server name: `127.0.0.1` (or `localhost`) | Port number: `25`
   - Leave **This server requires a secure connection (SSL)** unchecked and select **Anonymous authentication** $\rightarrow$ **OK** $\rightarrow$ **Next**.
5. Under **Manage Profile Security**, check **Public** and set **Default Profile** = **Yes** $\rightarrow$ **Next** $\rightarrow$ **Next** $\rightarrow$ **Finish**.
6. Right-click **SQL Server Agent** $\rightarrow$ **Properties** $\rightarrow$ **Alert System** $\rightarrow$ check **Enable mail profile**, select **Database Mail** and **`Papercut_Local_Profile`**, click **OK**, and **Restart** SQL Server Agent.

#### What it achieves
Enables SQL Server's asynchronous Service Broker-backed mail subsystem (`DatabaseMail.exe`), registers `Papercut_Local_Profile` as the default public mail profile, and links SQL Server Agent so jobs and alerts can send notifications through Papercut SMTP.

#### Key Learnings & Traps
- **Trap 1 (`Database Mail XPs` disabled by default):** SQL Server disables Database Mail out of the box for attack-surface reduction. Calling `sp_send_dbmail` before enabling `Database Mail XPs` raises **Msg 15281** (*"SQL Server blocked access to procedure 'dbo.sp_send_dbmail'..."*).
- **Trap 2 (Asynchronous Delivery):** `sp_send_dbmail` returns immediately (`Mail (Id: ...) queued.`) even if SMTP is down! Always inspect `msdb.dbo.sysmail_allitems` (`sent_status`: `sent`, `unsent`, `retrying`, `failed`) and `msdb.dbo.sysmail_event_log` when troubleshooting.
- **Trap 3 (SSL & Authentication with Papercut):** Papercut runs unencrypted on port `25` with anonymous authentication. Enabling SSL (`@enable_ssl = 1`) or passing Windows credentials causes delivery to fail.
- **Trap 4 (`127.0.0.1` vs `localhost`):** Using `127.0.0.1` avoids IPv6 `::1` resolution mismatches if Papercut is only bound to IPv4 loopback.
- **Trap 5 (One Default Profile Per Principal):** Calling `sysmail_add_principalprofile_sp` with `@is_default = 1` for `public` fails if another profile is already marked as the `public` default (`sysmail_principalprofile`). Always check before setting `@is_default = 1`.

---

## Part 6: `DatabaseMail.Notification` — Integrity Alerts, DDL Auditing & Impersonation

### Step 6.1 — Create & Test SQL Agent Job `CheckDB`
**Task:**
1. Create a SQL Agent job named **`CheckDB`**.
2. Run integrity checks (`DBCC CHECKDB`) across **all user and system databases**.
3. Get notified by an **HTML/CSS table-formatted email** if `CheckDB` finds any kind of corruption.
4. Test the solution.

#### How to do it
The key to sending a rich HTML table *only when corruption is found* is `DBCC CHECKDB (...) WITH NO_INFOMSGS, ALL_ERRORMSGS, TABLERESULTS`.
- When a database is **healthy**, `WITH NO_INFOMSGS, TABLERESULTS` returns **0 rows**.
- When **corruption exists**, it returns structured rows (`Error`, `Level`, `State`, `MessageText`, `RepairLevel`, `File`, `Page`, `Slot`, etc.) that we collect into a temp table across every `ONLINE` database and render as an HTML `<table>`.
- Wrapping each database check in `BEGIN TRY ... END TRY BEGIN CATCH ... END CATCH` ensures severe metadata/snapshot errors are also captured and emailed rather than aborting the loop prematurely.

```sql
USE [msdb];
GO

IF EXISTS (SELECT 1 FROM msdb.dbo.sysjobs WHERE name = N'CheckDB')
    EXEC msdb.dbo.sp_delete_job @job_name = N'CheckDB', @delete_unused_schedule = 1;
GO

EXEC dbo.sp_add_job
    @job_name    = N'CheckDB',
    @enabled     = 1,
    @description = N'Runs DBCC CHECKDB on all online system and user databases and sends an HTML/CSS email if corruption is detected.';
GO

EXEC dbo.sp_add_jobstep
    @job_name      = N'CheckDB',
    @step_name     = N'Run DBCC CHECKDB and Notify on Corruption',
    @subsystem     = N'TSQL',
    @database_name = N'master',
    @command       = N'
SET NOCOUNT ON;

IF OBJECT_ID(N''tempdb..#CheckDBResults'') IS NOT NULL DROP TABLE #CheckDBResults;
CREATE TABLE #CheckDBResults (
    Error        INT,
    [Level]      INT,
    [State]      INT,
    MessageText  NVARCHAR(4000),
    RepairLevel  NVARCHAR(128),
    [Status]     INT,
    [DbId]       INT,
    DbFragId     INT,
    ObjectId     INT,
    IndexId      INT,
    PartitionId  BIGINT,
    AllocUnitId  BIGINT,
    RidDbId      INT,
    RidPruId     INT,
    [File]       INT,
    [Page]       INT,
    Slot         INT,
    RefDbId      INT,
    RefPruId     INT,
    RefFile      INT,
    RefPage      INT,
    RefSlot      INT,
    Allocation   INT
);

IF OBJECT_ID(N''tempdb..#AllCorruption'') IS NOT NULL DROP TABLE #AllCorruption;
CREATE TABLE #AllCorruption (
    DatabaseName SYSNAME,
    Error        INT,
    [Level]      INT,
    [State]      INT,
    RepairLevel  NVARCHAR(128),
    FilePage     NVARCHAR(50),
    MessageText  NVARCHAR(4000)
);

DECLARE @DbName SYSNAME;
DECLARE @Sql    NVARCHAR(MAX);

DECLARE DbCursor CURSOR LOCAL FAST_FORWARD FOR
    SELECT name
    FROM sys.databases
    WHERE state_desc = N''ONLINE''
      AND source_database_id IS NULL -- exclude database snapshots
    ORDER BY database_id;

OPEN DbCursor;
FETCH NEXT FROM DbCursor INTO @DbName;

WHILE @@FETCH_STATUS = 0
BEGIN
    TRUNCATE TABLE #CheckDBResults;

    BEGIN TRY
        SET @Sql = N''DBCC CHECKDB ('' + QUOTENAME(@DbName) + N'') WITH NO_INFOMSGS, ALL_ERRORMSGS, TABLERESULTS;'';

        INSERT INTO #CheckDBResults
        EXEC (@Sql);

        -- Keep actual error/corruption rows (Level >= 11 or Error > 0)
        INSERT INTO #AllCorruption (DatabaseName, Error, [Level], [State], RepairLevel, FilePage, MessageText)
        SELECT
            @DbName,
            Error,
            [Level],
            [State],
            ISNULL(RepairLevel, N''N/A''),
            CASE
                WHEN [File] IS NOT NULL AND [Page] IS NOT NULL
                THEN CONCAT([File], N'':'', [Page])
                ELSE N''-''
            END,
            ISNULL(MessageText, N''-'')
        FROM #CheckDBResults
        WHERE Error > 0 OR [Level] >= 11 OR MessageText LIKE N''%corrupt%'' OR MessageText LIKE N''%consistency error%'';
    END TRY
    BEGIN CATCH
        INSERT INTO #AllCorruption (DatabaseName, Error, [Level], [State], RepairLevel, FilePage, MessageText)
        VALUES (
            @DbName,
            ERROR_NUMBER(),
            ERROR_SEVERITY(),
            ERROR_STATE(),
            N''Check Failed'',
            N''-'',
            ISNULL(ERROR_MESSAGE(), N''Unknown error'')
        );
    END CATCH

    FETCH NEXT FROM DbCursor INTO @DbName;
END

CLOSE DbCursor;
DEALLOCATE DbCursor;

-- Send HTML/CSS email ONLY if corruption or check errors were found
IF EXISTS (SELECT 1 FROM #AllCorruption)
BEGIN
    DECLARE @TableRows NVARCHAR(MAX);
    DECLARE @HtmlBody  NVARCHAR(MAX);
    DECLARE @Subject   NVARCHAR(255) = N''[CRITICAL] DBCC CHECKDB Corruption Detected on '' + @@SERVERNAME;

    SELECT @TableRows = CAST((
        SELECT
            td = DatabaseName,                                    N'''',
            td = CAST(Error AS NVARCHAR(20)),                     N'''',
            td = CAST([Level] AS NVARCHAR(20)),                   N'''',
            td = FilePage,                                        N'''',
            td = RepairLevel,                                     N'''',
            td = MessageText
        FROM #AllCorruption
        ORDER BY DatabaseName, [Level] DESC, Error
        FOR XML PATH(''tr''), TYPE
    ) AS NVARCHAR(MAX));

    SET @HtmlBody = N''
    <html>
    <head>
        <style>
            body { font-family: Segoe UI, Arial, sans-serif; color: #1f2937; background-color: #f9fafb; margin: 0; padding: 20px; }
            .card { background: #ffffff; border: 1px solid #e5e7eb; border-radius: 8px; padding: 20px; max-width: 960px; }
            h2 { color: #b91c1c; margin-top: 0; }
            .meta { font-size: 13px; color: #4b5563; margin-bottom: 16px; }
            table { border-collapse: collapse; width: 100%; font-size: 13px; }
            th { background-color: #991b1b; color: #ffffff; text-align: left; padding: 10px 12px; border: 1px solid #7f1d1d; }
            td { padding: 8px 12px; border: 1px solid #e5e7eb; vertical-align: top; }
            tr:nth-child(even) td { background-color: #fef2f2; }
        </style>
    </head>
    <body>
        <div class="card">
            <h2>DBCC CHECKDB Corruption Alert</h2>
            <div class="meta">
                <strong>Server:</strong> '' + @@SERVERNAME + N'' &nbsp;|&nbsp;
                <strong>Detected At:</strong> '' + CONVERT(NVARCHAR(30), SYSDATETIME(), 120) + N''
            </div>
            <table>
                <thead>
                    <tr>
                        <th>Database</th>
                        <th>Error</th>
                        <th>Severity</th>
                        <th>File:Page</th>
                        <th>Min Repair Level</th>
                        <th>Details</th>
                    </tr>
                </thead>
                <tbody>'' + ISNULL(@TableRows, N'''') + N''</tbody>
            </table>
        </div>
    </body>
    </html>'';

    EXEC msdb.dbo.sp_send_dbmail
        @profile_name = N''Papercut_Local_Profile'',
        @recipients   = N''dba@anywhere.example'',
        @subject      = @Subject,
        @body         = @HtmlBody,
        @body_format  = N''HTML'',
        @importance   = N''HIGH'';
END
';
GO

EXEC dbo.sp_add_jobserver
    @job_name    = N'CheckDB',
    @server_name = N'(local)';
GO
```

#### Testing the `CheckDB` Job
1. **Baseline clean run:**
   ```sql
   EXEC msdb.dbo.sp_start_job @job_name = N'CheckDB';
   ```
   Verify in `msdb.dbo.sysjobhistory` that the job succeeds and **no email** is sent when all databases are healthy.
2. **Test corruption detection safely in a disposable database:**
   *(Warning: **Never** run `DBCC WRITEPAGE` on a real database—only on a brand-new disposable test database `CorruptTestDB`, or restore a sample corrupt `.bak` from Part 7!)*
   ```sql
   USE [master];
   GO
   CREATE DATABASE [CorruptTestDB];
   GO
   USE [CorruptTestDB];
   GO
   CREATE TABLE dbo.TestData (ID INT IDENTITY(1,1) PRIMARY KEY, Payload CHAR(2000) DEFAULT 'A');
   INSERT INTO dbo.TestData DEFAULT VALUES;
   GO 10

   -- Find the first data page (PageType = 1) of dbo.TestData
   DECLARE @FileId INT, @PageId INT;
   SELECT TOP (1) @FileId = allocated_page_file_id, @PageId = allocated_page_page_id
   FROM sys.dm_db_database_page_allocations(DB_ID(N'CorruptTestDB'), OBJECT_ID(N'dbo.TestData'), NULL, NULL, N'DETAILED')
   WHERE page_type = 1 AND is_allocated = 1;

   -- Intentionally corrupt 4 bytes inside the page header/slot in SINGLE_USER lab mode
   ALTER DATABASE [CorruptTestDB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
   DBCC WRITEPAGE (N'CorruptTestDB', @FileId, @PageId, 0, 4, 0xFFFFFFFF, 1);
   ALTER DATABASE [CorruptTestDB] SET MULTI_USER;
   GO

   -- Run the CheckDB SQL Agent job and watch Papercut SMTP!
   EXEC msdb.dbo.sp_start_job @job_name = N'CheckDB';
   GO
   ```
   Check **Papercut SMTP**: you should receive `[CRITICAL] DBCC CHECKDB Corruption Detected` with a styled HTML table showing `CorruptTestDB`, the exact `File:Page`, `Min Repair Level`, and error message.
3. **Clean up the test database afterwards:**
   ```sql
   USE [master];
   GO
   IF DB_ID(N'CorruptTestDB') IS NOT NULL
   BEGIN
       ALTER DATABASE [CorruptTestDB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
       DROP DATABASE [CorruptTestDB];
   END
   GO
   ```

#### What it achieves
Continuously protects every system (`master`, `model`, `msdb`, `tempdb`) and user database by automating integrity verification and immediately alerting the DBA with actionable page/repair metadata.

#### Key Learnings & Traps
- **Trap 1 (`TABLERESULTS` Schema):** `DBCC CHECKDB ... WITH TABLERESULTS` has 23 columns in modern SQL Server versions; your `#CheckDBResults` temp table must match all 23 columns exactly or `INSERT INTO ... EXEC` will fail with a column-count mismatch.
- **Trap 2 (`tempdb` Snapshot Limitation):** `DBCC CHECKDB (N'tempdb')` cannot create an internal database snapshot, so SQL Server runs `CHECKALLOC` and `CHECKCATALOG` directly and skips snapshot-based checks.
- **Trap 3 (XML-Encoding Safety):** Building HTML rows via `FOR XML PATH('tr'), TYPE` automatically escapes `<`, `>`, and `&` inside error messages so malformed text never breaks your HTML table.

---

### Step 6.2 — Create SQL Agent Job `DatabaseDML` (Database & User Create/Delete Alerts)
**Task:**
1. Create a SQL Agent job named **`DatabaseDML`** with two steps:
   - **Step 1:** Get notified by email when a **database** is created or deleted and **who performed the operation**.
   - **Step 2:** Get notified by email when a **database user** is created or deleted and **who performed the operation**.
2. Format emails cleanly using **HTML and CSS tables** (rows and columns).

> [!NOTE]
> **Terminology Note (`DatabaseDML` vs. DDL):** Even though the assignment names the job `DatabaseDML`, `CREATE DATABASE`, `DROP DATABASE`, `CREATE USER`, and `DROP USER` are actually **DDL (Data Definition Language)** / **DCL** operations—not DML (`INSERT`, `UPDATE`, `DELETE`).

#### How to do it
SQL Server's **Default Trace** (`sys.fn_trace_gettable`) is enabled out of the box and automatically records:
- **Database Create / Delete:** `EventClass IN (46, 47)` (`Object:Created` / `Object:Deleted`) where `ObjectType = 16964` (`Database`) and `EventSubClass = 1` (`Commit`).
- **Database User Create / Delete:** `EventClass = 109` (`Audit Add DB User Event`) where `EventSubClass IN (1, 2, 3, 4)` (`1 = Add`, `2 = Drop`, `3 = Grant DB Access`, `4 = Revoke DB Access`).
- **Impersonation Tracking (`LoginName` vs. `SessionLoginName`):** Crucially, the Default Trace logs **both** `LoginName` (the effective/impersonated identity, e.g., `John`) **and** `SessionLoginName` (the real authenticated login that opened the connection and ran `EXECUTE AS`).

First, create a small watermark table in `msdb` so each job step only emails **new** events since the previous run (avoiding duplicate emails):

```sql
USE [msdb];
GO

IF OBJECT_ID(N'dbo.DBA_TraceWatermark', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.DBA_TraceWatermark (
        CheckKey      VARCHAR(50) NOT NULL PRIMARY KEY,
        LastEventTime DATETIME2(3) NOT NULL
    );

    -- Initialize watermarks to current time (or slightly in the past to catch immediate tests)
    INSERT INTO dbo.DBA_TraceWatermark (CheckKey, LastEventTime)
    VALUES ('DATABASE_DDL', DATEADD(MINUTE, -5, GETDATE())),
           ('DBUSER_DDL',   DATEADD(MINUTE, -5, GETDATE()));
END
GO
```

Now create the **`DatabaseDML`** SQL Agent job with **Step 1** (Database Create/Delete) and **Step 2** (Database User Create/Delete):

```sql
USE [msdb];
GO

IF EXISTS (SELECT 1 FROM msdb.dbo.sysjobs WHERE name = N'DatabaseDML')
    EXEC msdb.dbo.sp_delete_job @job_name = N'DatabaseDML', @delete_unused_schedule = 1;
GO

EXEC dbo.sp_add_job
    @job_name    = N'DatabaseDML',
    @enabled     = 1,
    @description = N'Monitors Default Trace for Database and Database User Create/Delete events and sends styled HTML table alerts.';
GO

-- ============================================================================
-- STEP 1: Notify when a Database is created or deleted (and who did it)
-- ============================================================================
EXEC dbo.sp_add_jobstep
    @job_name          = N'DatabaseDML',
    @step_name         = N'Notify Database Create or Delete',
    @step_id           = 1,
    @subsystem         = N'TSQL',
    @database_name     = N'msdb',
    @on_success_action = 3, -- Go to next step
    @on_fail_action    = 3, -- Continue to Step 2 even if Step 1 fails
    @command           = N'
SET NOCOUNT ON;

DECLARE @TracePath NVARCHAR(260);
SELECT @TracePath = [path] FROM sys.traces WHERE is_default = 1;

IF @TracePath IS NULL RETURN;

DECLARE @LastChecked DATETIME2(3);
SELECT @LastChecked = LastEventTime
FROM msdb.dbo.DBA_TraceWatermark
WHERE CheckKey = ''DATABASE_DDL'';

IF OBJECT_ID(N''tempdb..#DbEvents'') IS NOT NULL DROP TABLE #DbEvents;

SELECT
    CASE t.EventClass
        WHEN 46 THEN N''CREATED''
        WHEN 47 THEN N''DELETED''
    END AS Operation,
    COALESCE(t.DatabaseName, t.ObjectName, N''-'') AS DatabaseName,
    ISNULL(t.LoginName, N''-'')                    AS EffectiveLogin,
    ISNULL(t.SessionLoginName, N''-'')             AS OriginalLogin,
    ISNULL(t.HostName, N''-'')                     AS HostName,
    ISNULL(t.ApplicationName, N''-'')              AS ApplicationName,
    t.StartTime
INTO #DbEvents
FROM sys.fn_trace_gettable(@TracePath, DEFAULT) t
WHERE t.EventClass IN (46, 47)   -- 46 = Object:Created, 47 = Object:Deleted
  AND t.ObjectType = 16964       -- 16964 = Database
  AND t.EventSubClass = 1        -- 1 = Commit (avoids duplicate Begin/Commit rows)
  AND ISNULL(t.IsSystem, 0) = 0  -- Ignore internal system/DBCC snapshot events
  AND COALESCE(t.DatabaseName, t.ObjectName, N'''') <> N''tempdb''
  AND COALESCE(t.DatabaseName, t.ObjectName, N'''') NOT LIKE N''%_MSSQL_DBCC%''
  AND t.StartTime > @LastChecked;

IF EXISTS (SELECT 1 FROM #DbEvents)
BEGIN
    DECLARE @TableRows NVARCHAR(MAX);
    DECLARE @HtmlBody  NVARCHAR(MAX);
    DECLARE @Subject   NVARCHAR(255) = N''[SQL Audit] Database Create/Delete Detected on '' + @@SERVERNAME;

    SELECT @TableRows = CAST((
        SELECT
            td = Operation,                                       N'''',
            td = DatabaseName,                                    N'''',
            td = EffectiveLogin,                                  N'''',
            td = OriginalLogin,                                   N'''',
            td = HostName,                                        N'''',
            td = ApplicationName,                                 N'''',
            td = CONVERT(NVARCHAR(23), StartTime, 121)
        FROM #DbEvents
        ORDER BY StartTime ASC
        FOR XML PATH(''tr''), TYPE
    ) AS NVARCHAR(MAX));

    SET @HtmlBody = N''
    <html>
    <head>
        <style>
            body { font-family: Segoe UI, Arial, sans-serif; color: #1f2937; background-color: #f3f4f6; margin: 0; padding: 20px; }
            .card { background: #ffffff; border: 1px solid #d1d5db; border-radius: 8px; padding: 20px; max-width: 1000px; }
            h2 { color: #1d4ed8; margin-top: 0; }
            p.sub { color: #4b5563; font-size: 13px; }
            table { border-collapse: collapse; width: 100%; font-size: 13px; margin-top: 12px; }
            th { background-color: #1e3a8a; color: #ffffff; text-align: left; padding: 10px 12px; border: 1px solid #1e40af; }
            td { padding: 8px 12px; border: 1px solid #e5e7eb; }
            tr:nth-child(even) td { background-color: #f8fafc; }
        </style>
    </head>
    <body>
        <div class="card">
            <h2>Database Creation / Deletion Audit</h2>
            <p class="sub">Server: <strong>'' + @@SERVERNAME + N''</strong> | Note: <em>OriginalLogin</em> reveals the real account if <code>EXECUTE AS</code> impersonation was used.</p>
            <table>
                <thead>
                    <tr>
                        <th>Operation</th>
                        <th>Database Name</th>
                        <th>Effective Login</th>
                        <th>Original Login</th>
                        <th>Host</th>
                        <th>Application</th>
                        <th>Timestamp</th>
                    </tr>
                </thead>
                <tbody>'' + ISNULL(@TableRows, N'''') + N''</tbody>
            </table>
        </div>
    </body>
    </html>'';

    EXEC msdb.dbo.sp_send_dbmail
        @profile_name = N''Papercut_Local_Profile'',
        @recipients   = N''dba@anywhere.example'',
        @subject      = @Subject,
        @body         = @HtmlBody,
        @body_format  = N''HTML'';

    UPDATE msdb.dbo.DBA_TraceWatermark
    SET LastEventTime = (SELECT MAX(StartTime) FROM #DbEvents)
    WHERE CheckKey = ''DATABASE_DDL'';
END
';
GO

-- ============================================================================
-- STEP 2: Notify when a Database User is created or deleted (and who did it)
-- ============================================================================
EXEC dbo.sp_add_jobstep
    @job_name          = N'DatabaseDML',
    @step_name         = N'Notify Database User Create or Delete',
    @step_id           = 2,
    @subsystem         = N'TSQL',
    @database_name     = N'msdb',
    @on_success_action = 1, -- Quit with success
    @command           = N'
SET NOCOUNT ON;

DECLARE @TracePath NVARCHAR(260);
SELECT @TracePath = [path] FROM sys.traces WHERE is_default = 1;

IF @TracePath IS NULL RETURN;

DECLARE @LastChecked DATETIME2(3);
SELECT @LastChecked = LastEventTime
FROM msdb.dbo.DBA_TraceWatermark
WHERE CheckKey = ''DBUSER_DDL'';

IF OBJECT_ID(N''tempdb..#UserEvents'') IS NOT NULL DROP TABLE #UserEvents;

SELECT
    CASE t.EventSubClass
        WHEN 1 THEN N''USER CREATED (Add)''
        WHEN 2 THEN N''USER DELETED (Drop)''
        WHEN 3 THEN N''GRANT DB ACCESS''
        WHEN 4 THEN N''REVOKE DB ACCESS''
        ELSE CONCAT(N''SubClass '', t.EventSubClass)
    END AS Operation,
    ISNULL(t.DatabaseName, N''-'')                         AS DatabaseName,
    COALESCE(t.TargetUserName, t.TargetLoginName, N''-'')  AS TargetDatabaseUser,
    ISNULL(t.LoginName, N''-'')                            AS EffectiveLogin,
    ISNULL(t.SessionLoginName, N''-'')                     AS OriginalLogin,
    ISNULL(t.HostName, N''-'')                             AS HostName,
    ISNULL(t.ApplicationName, N''-'')                      AS ApplicationName,
    t.StartTime
INTO #UserEvents
FROM sys.fn_trace_gettable(@TracePath, DEFAULT) t
WHERE t.EventClass = 109               -- 109 = Audit Add DB User Event
  AND t.EventSubClass IN (1, 2, 3, 4)
  AND t.StartTime > @LastChecked;

IF EXISTS (SELECT 1 FROM #UserEvents)
BEGIN
    DECLARE @TableRows NVARCHAR(MAX);
    DECLARE @HtmlBody  NVARCHAR(MAX);
    DECLARE @Subject   NVARCHAR(255) = N''[SQL Audit] Database User Create/Delete Detected on '' + @@SERVERNAME;

    SELECT @TableRows = CAST((
        SELECT
            td = Operation,                                       N'''',
            td = DatabaseName,                                    N'''',
            td = TargetDatabaseUser,                              N'''',
            td = EffectiveLogin,                                  N'''',
            td = OriginalLogin,                                   N'''',
            td = HostName,                                        N'''',
            td = ApplicationName,                                 N'''',
            td = CONVERT(NVARCHAR(23), StartTime, 121)
        FROM #UserEvents
        ORDER BY StartTime ASC
        FOR XML PATH(''tr''), TYPE
    ) AS NVARCHAR(MAX));

    SET @HtmlBody = N''
    <html>
    <head>
        <style>
            body { font-family: Segoe UI, Arial, sans-serif; color: #1f2937; background-color: #f3f4f6; margin: 0; padding: 20px; }
            .card { background: #ffffff; border: 1px solid #d1d5db; border-radius: 8px; padding: 20px; max-width: 1050px; }
            h2 { color: #0f766e; margin-top: 0; }
            p.sub { color: #4b5563; font-size: 13px; }
            table { border-collapse: collapse; width: 100%; font-size: 13px; margin-top: 12px; }
            th { background-color: #115e59; color: #ffffff; text-align: left; padding: 10px 12px; border: 1px solid #134e4a; }
            td { padding: 8px 12px; border: 1px solid #e5e7eb; }
            tr:nth-child(even) td { background-color: #f0fdfa; }
        </style>
    </head>
    <body>
        <div class="card">
            <h2>Database User Creation / Deletion Audit</h2>
            <p class="sub">Server: <strong>'' + @@SERVERNAME + N''</strong> | Tracked via Default Trace (EventClass 109)</p>
            <table>
                <thead>
                    <tr>
                        <th>Operation</th>
                        <th>Database</th>
                        <th>Target User</th>
                        <th>Effective Login</th>
                        <th>Original Login</th>
                        <th>Host</th>
                        <th>Application</th>
                        <th>Timestamp</th>
                    </tr>
                </thead>
                <tbody>'' + ISNULL(@TableRows, N'''') + N''</tbody>
            </table>
        </div>
    </body>
    </html>'';

    EXEC msdb.dbo.sp_send_dbmail
        @profile_name = N''Papercut_Local_Profile'',
        @recipients   = N''dba@anywhere.example'',
        @subject      = @Subject,
        @body         = @HtmlBody,
        @body_format  = N''HTML'';

    UPDATE msdb.dbo.DBA_TraceWatermark
    SET LastEventTime = (SELECT MAX(StartTime) FROM #UserEvents)
    WHERE CheckKey = ''DBUSER_DDL'';
END
';
GO

EXEC dbo.sp_add_jobserver
    @job_name    = N'DatabaseDML',
    @server_name = N'(local)';
GO
```

*(Optional: Attach a recurring SQL Agent schedule—e.g., every 1 or 5 minutes—if you want `DatabaseDML` to run continuously in the background rather than manually.)*

---

### Step 6.3 — Test `DatabaseDML` Using Identity Impersonation (`John`)
**Task:**
1. As a `sysadmin`, create a server login named **`John`** that can create and delete databases.
2. Switch your identity to **`John`** and create a new database as if you were `John`.
3. Revert back to your initial identity.
4. Also test deleting the database and creating/deleting a database user, then execute `DatabaseDML` and verify the HTML emails in Papercut SMTP.

#### How to do it
```sql
USE [master];
GO

-- 1. Create SQL Login 'John' (requires Mixed Mode Auth if John were logging in interactively,
--    though sysadmin impersonation via EXECUTE AS works even under Windows-only mode!)
IF SUSER_ID(N'John') IS NULL
BEGIN
    CREATE LOGIN [John]
    WITH PASSWORD = N'StrongLabPass!2026',
         CHECK_POLICY = ON;
END
GO

-- Grant John permission to create and delete databases (dbcreator server role)
ALTER SERVER ROLE [dbcreator] ADD MEMBER [John];
GO

-- Check identity BEFORE switching
SELECT SUSER_SNAME() AS EffectiveLogin, ORIGINAL_LOGIN() AS OriginalLogin;

-- 2. Fake your SQL Server identity (Impersonate John)
EXECUTE AS LOGIN = N'John';
GO

-- Confirm we are now acting as John (OriginalLogin still records the real sysadmin!)
SELECT SUSER_SNAME() AS EffectiveLogin, ORIGINAL_LOGIN() AS OriginalLogin;

-- Create a new database as John
CREATE DATABASE [JohnsLabDB];
GO

-- 3. Revert back to your initial sysadmin identity
REVERT;
GO

SELECT SUSER_SNAME() AS EffectiveLoginAfterRevert, ORIGINAL_LOGIN() AS OriginalLogin;
GO

-- 4. Test Database User Create & Delete inside JohnsLabDB
USE [JohnsLabDB];
GO
CREATE USER [LabAppUser] WITHOUT LOGIN;
DROP USER [LabAppUser];
GO

-- 5. Also test Database Delete (as John, or as yourself)
USE [master];
GO
EXECUTE AS LOGIN = N'John';
DROP DATABASE [JohnsLabDB];
REVERT;
GO

-- 6. Run the DatabaseDML job and check Papercut SMTP!
EXEC msdb.dbo.sp_start_job @job_name = N'DatabaseDML';
GO
```

#### What it achieves
Demonstrates `EXECUTE AS LOGIN` impersonation and proves that the `DatabaseDML` job detects both database and user create/delete events—while exposing **both** the impersonated `EffectiveLogin` (`John`) and the real `OriginalLogin` (your Windows sysadmin account) in the HTML email table!

#### Key Learnings & Traps
- **Why `dbcreator` (vs. `CREATE ANY DATABASE` alone):** Adding `John` to the `dbcreator` fixed server role allows `John` to `CREATE`, `ALTER`, `DROP`, and `RESTORE` databases. If you only run `GRANT CREATE ANY DATABASE TO [John]`, `John` can create databases and drop databases *he owns*, but cannot drop databases owned by other logins unless granted `ALTER ANY DATABASE`.
- **Impersonation Security & Auditing (`EXECUTE AS`):** A `sysadmin` can impersonate any server login using `EXECUTE AS LOGIN = N'...'` without knowing their password. However, SQL Server never hides the true caller: `ORIGINAL_LOGIN()` and Default Trace's `SessionLoginName` still record the underlying authenticated session.
- **Default Trace Rollover Caveat:** Default Trace maintains up to 5 rolling 20 MB `.trc` files (`100 MB` total). On high-traffic production servers, events can roll off quickly—for long-term compliance auditing, use **SQL Server Audit** or **Extended Events**.

---

### Step 6.4 — Theory Question: Receiving Critical Alerts When Company Mail Services Are Offline
**Question:** *You rely on mail services for business critical notifications. How do you receive critical information about SQL Server and databases if the company's mail services is offline?*

- **Answer:** Never rely on a single corporate SMTP server as a single point of failure for critical database alerts:
  1. **Failover SMTP Account / Local Store-and-Forward Relay:**
     - A Database Mail **Profile** supports multiple **Accounts** with sequence numbers (`@sequence_number = 1, 2, ...`). Add a secondary/external SMTP gateway as sequence `2`, or route through a local SMTP smart-host relay that spools messages on disk and retries delivery when corporate mail recovers.
  2. **Out-of-Band Monitoring & Non-Email Alert Channels:**
     - Use dedicated monitoring tools (e.g., Redgate SQL Monitor, SolarWinds DPA, Datadog, SCOM, Zabbix, or Prometheus + Alertmanager) that poll SQL Server health independently and dispatch alerts via **SMS / PagerDuty / Opsgenie**, **Microsoft Teams / Slack webhooks**, **mobile push notifications**, or **SNMP traps**—all of which bypass corporate Exchange/SMTP entirely.
  3. **Windows Application Event Log & SQL Server Error Log Forwarding:**
     - Configure SQL Server Agent Alerts (`sp_add_alert`) and `DBCC CHECKDB` jobs (`WITH LOG`) to write critical errors to the **Windows Application Event Log** and **SQL Server Error Log**. Endpoint log shippers (e.g., Azure Monitor Agent, Splunk, Elastic/Winlogbeat) forward those logs out-of-band even when SMTP is dead.
  4. **Local Persistent Audit Table & Dead-Letter Checks:**
     - Log critical findings to a local DBA utility table before calling `sp_send_dbmail`, and monitor `msdb.dbo.sysmail_faileditems` / `sysmail_unsentitems` so alerts aren't silently lost during an outage.

---

## Part 7: Self-Study — Steve Stedman's Database Corruption Challenges

**Reference:** `https://stevestedman.com/server-health/database-corruption-challenge/`

Steve Stedman's **Database Corruption Challenge** is a classic set of 10+ real-world corruption scenarios (corrupted clustered/non-clustered indexes, damaged `LOB` pages, corrupt `sys` metadata, damaged transaction logs, etc.) originally built for hands-on DBA training.

#### How to Safely Practice in Your Lab
1. **Download a challenge `.bak` file** (start with *Week 1* or *Week 2*—note that older challenges were backed up on earlier SQL Server versions and restore cleanly onto SQL Server 2025 with `WITH MOVE`).
2. **Restore it under an isolated name** into `C:\Exo\Database` (inspect `RESTORE FILELISTONLY` first!).
3. **Run your new `CheckDB` SQL Agent job** (from Step 6.1) or `DBCC CHECKDB (...) WITH NO_INFOMSGS, ALL_ERRORMSGS` to see the exact corruption report and receive the HTML alert in Papercut SMTP.
4. **Practice zero-data-loss recovery techniques** before ever resorting to `REPAIR_ALLOW_DATA_LOSS`:
   - Inspect damaged 8 KB pages with `DBCC TRACEON (3604); DBCC PAGE (DBName, FileId, PageId, 3);`
   - Determine whether the corruption is only in a **Non-Clustered Index** (fixable by rebuilding/recreating the index) vs. a **Clustered Index / Heap** (fixable by restoring from a clean backup + log tail, or extracting uncorrupted rows / reconstructing from non-clustered covering indexes).
5. **Drop the challenge database** when finished so your `CheckDB` job returns to a clean baseline.

---

## Part 8: System-Versioned Temporal Tables (`AdventureWorksLT2022` History Table)

A **System-Versioned Temporal Table** automatically maintains a full historical audit trail of every `UPDATE` and `DELETE` in a paired **History Table**, letting you query data *"as of"* any point in time (`FOR SYSTEM_TIME AS OF ...`).

### Step 8.1 — T-SQL Eligibility Check Script Across All Tables in a Database
**Task:** Create a T-SQL script that accepts a database variable, loops through all tables in that database, checks if each table meets the requirements for a system-versioned history table, and outputs a list of eligible table names **prefixed with schema name**.

#### Requirements Checked by the Script
For an existing table in SQL Server to be converted into a **system-versioned temporal table** (with a paired history table):
1. Must be a **user table** (`is_ms_shipped = 0`) and **not already temporal or a history table** (`temporal_type = 0`).
2. Must have a **Primary Key** defined (`OBJECTPROPERTY(object_id, 'TableHasPrimaryKey') = 1`).
3. Must **not** be a `FILETABLE` (`is_filetable = 0`) and must **not** contain `FILESTREAM` columns (`filestream_data_space_id IS NULL` and no `is_filestream = 1` column).
4. Must **not** be an external table (`is_external = 0`), graph node/edge table (`is_node = 0 AND is_edge = 0`), or ledger table (`ledger_type = 0`).
5. Must **not** have any **`INSTEAD OF` triggers** (`is_instead_of_trigger = 1`), because `INSTEAD OF` triggers are prohibited on temporal tables.
*(Note: In SQL Server 2017–2025, `ON DELETE/UPDATE CASCADE` foreign keys and computed columns are supported on the current table, though computed columns become regular static columns in the history table.)*

#### How to do it
```sql
USE [master];
GO

SET NOCOUNT ON;

-- ============================================================================
-- INPUT VARIABLE: Set target database name
-- ============================================================================
DECLARE @DatabaseName SYSNAME = N'AdventureWorksLT2022';

IF DB_ID(@DatabaseName) IS NULL
BEGIN
    RAISERROR(N'Database "%s" does not exist.', 16, 1, @DatabaseName);
    RETURN;
END

-- Staging table for all tables discovered in @DatabaseName
IF OBJECT_ID(N'tempdb..#TableList') IS NOT NULL DROP TABLE #TableList;
CREATE TABLE #TableList (
    RowID          INT IDENTITY(1,1) PRIMARY KEY,
    SchemaName     SYSNAME,
    TableName      SYSNAME,
    FullTableName  NVARCHAR(300),
    IsEligible     BIT DEFAULT 0,
    IneligibleReason NVARCHAR(500) NULL
);

DECLARE @Sql NVARCHAR(MAX);

-- Populate table list from target database
SET @Sql = N'
SELECT
    s.name AS SchemaName,
    t.name AS TableName,
    s.name + N''.'' + t.name AS FullTableName
FROM ' + QUOTENAME(@DatabaseName) + N'.sys.tables t
JOIN ' + QUOTENAME(@DatabaseName) + N'.sys.schemas s ON t.schema_id = s.schema_id
WHERE t.is_ms_shipped = 0
ORDER BY s.name, t.name;';

INSERT INTO #TableList (SchemaName, TableName, FullTableName)
EXEC (@Sql);

-- Loop through every table in @DatabaseName and evaluate temporal requirements
DECLARE @CurrentRowID  INT = 1;
DECLARE @MaxRowID      INT = ISNULL((SELECT MAX(RowID) FROM #TableList), 0);
DECLARE @SchemaName    SYSNAME;
DECLARE @TableName     SYSNAME;
DECLARE @HasPK         BIT;
DECLARE @TemporalType  TINYINT;
DECLARE @IsUnsupported BIT;
DECLARE @HasInsteadOf  BIT;
DECLARE @Reason        NVARCHAR(500);

WHILE @CurrentRowID <= @MaxRowID
BEGIN
    SELECT @SchemaName = SchemaName, @TableName = TableName
    FROM #TableList
    WHERE RowID = @CurrentRowID;

    SET @HasPK         = 0;
    SET @TemporalType  = 0;
    SET @IsUnsupported = 0;
    SET @HasInsteadOf  = 0;
    SET @Reason        = N'';

    SET @Sql = N'
    SELECT
        @pHasPK = CASE WHEN EXISTS (
            SELECT 1 FROM ' + QUOTENAME(@DatabaseName) + N'.sys.key_constraints kc
            WHERE kc.parent_object_id = t.object_id AND kc.type = ''PK''
        ) THEN 1 ELSE 0 END,
        @pTemporalType = t.temporal_type,
        @pIsUnsupported = CASE WHEN (
            t.is_filetable = 1
            OR t.is_external = 1
            OR t.is_node = 1
            OR t.is_edge = 1
            OR t.ledger_type <> 0
            OR t.filestream_data_space_id IS NOT NULL
            OR EXISTS (
                SELECT 1 FROM ' + QUOTENAME(@DatabaseName) + N'.sys.columns c
                WHERE c.object_id = t.object_id AND c.is_filestream = 1
            )
        ) THEN 1 ELSE 0 END,
        @pHasInsteadOf = CASE WHEN EXISTS (
            SELECT 1 FROM ' + QUOTENAME(@DatabaseName) + N'.sys.triggers tr
            WHERE tr.parent_id = t.object_id AND tr.is_instead_of_trigger = 1
        ) THEN 1 ELSE 0 END
    FROM ' + QUOTENAME(@DatabaseName) + N'.sys.tables t
    JOIN ' + QUOTENAME(@DatabaseName) + N'.sys.schemas s ON t.schema_id = s.schema_id
    WHERE s.name = @pSchemaName AND t.name = @pTableName;';

    EXEC sp_executesql
        @Sql,
        N'@pSchemaName SYSNAME, @pTableName SYSNAME, @pHasPK BIT OUTPUT, @pTemporalType TINYINT OUTPUT, @pIsUnsupported BIT OUTPUT, @pHasInsteadOf BIT OUTPUT',
        @pSchemaName    = @SchemaName,
        @pTableName     = @TableName,
        @pHasPK         = @HasPK OUTPUT,
        @pTemporalType  = @TemporalType OUTPUT,
        @pIsUnsupported = @IsUnsupported OUTPUT,
        @pHasInsteadOf  = @HasInsteadOf OUTPUT;

    IF @TemporalType <> 0
        SET @Reason += N'Already a temporal or history table; ';
    IF @HasPK = 0
        SET @Reason += N'Missing Primary Key; ';
    IF @IsUnsupported = 1
        SET @Reason += N'Uses FileTable/FILESTREAM/External/Graph/Ledger; ';
    IF @HasInsteadOf = 1
        SET @Reason += N'Has INSTEAD OF trigger; ';

    UPDATE #TableList
    SET IsEligible       = CASE WHEN LEN(@Reason) = 0 THEN 1 ELSE 0 END,
        IneligibleReason = NULLIF(@Reason, N'')
    WHERE RowID = @CurrentRowID;

    SET @CurrentRowID += 1;
END

-- Required Output: Schema-prefixed list of tables where a history table can be applied
SELECT FullTableName AS [EligibleTables_For_HistoryTable]
FROM #TableList
WHERE IsEligible = 1
ORDER BY FullTableName;

-- Optional Diagnostic View: See all tables and any blockers
-- SELECT FullTableName, IsEligible, IneligibleReason FROM #TableList ORDER BY FullTableName;
GO
```

#### Expected Result on `AdventureWorksLT2022`
Every standard table in `AdventureWorksLT2022` (`dbo.BuildVersion`, `dbo.ErrorLog`, `SalesLT.Address`, `SalesLT.Customer`, `SalesLT.CustomerAddress`, `SalesLT.Product`, `SalesLT.ProductCategory`, `SalesLT.ProductDescription`, `SalesLT.ProductModel`, `SalesLT.ProductModelProductDescription`, `SalesLT.SalesOrderDetail`, `SalesLT.SalesOrderHeader`, plus `SalesLT.TableA` from Step 1.8) has a Primary Key and no `FILESTREAM` or `INSTEAD OF` triggers, so all of them appear in `[EligibleTables_For_HistoryTable]`.

---

### Step 8.2 — Enable System-Versioning (History Table) on `SalesLT.Product`
**Task:** Choose one table from the eligible list (e.g., `SalesLT.Product`) and create a history table for it.

#### How to do it
Because `SalesLT.Product` already contains existing rows, we:
1. Add the two mandatory `DATETIME2` period columns (`ValidFrom` and `ValidTo`) with `DEFAULT` constraints (and `HIDDEN` so existing `SELECT *` queries continue returning the original columns seamlessly).
2. Define `PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo)`.
3. Enable `SYSTEM_VERSIONING = ON` and explicitly name the history table `SalesLT.ProductHistory` (so SQL Server doesn't generate a random name like `MSSQL_TemporalHistoryFor_...`).

```sql
USE [AdventureWorksLT2022];
GO

-- 1. Add temporal period columns with defaults for existing rows, and mark them HIDDEN
ALTER TABLE SalesLT.Product
ADD
    ValidFrom DATETIME2 GENERATED ALWAYS AS ROW START HIDDEN NOT NULL
        CONSTRAINT DF_Product_ValidFrom DEFAULT SYSUTCDATETIME(),
    ValidTo   DATETIME2 GENERATED ALWAYS AS ROW END   HIDDEN NOT NULL
        CONSTRAINT DF_Product_ValidTo   DEFAULT CONVERT(DATETIME2, '9999-12-31 23:59:59.9999999'),
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo);
GO

-- 2. Enable System-Versioning and create SalesLT.ProductHistory
ALTER TABLE SalesLT.Product
SET (SYSTEM_VERSIONING = ON (HISTORY_TABLE = SalesLT.ProductHistory));
GO

-- 3. Verify temporal metadata in sys.tables
SELECT
    SCHEMA_NAME(t.schema_id) + N'.' + t.name AS TableName,
    t.temporal_type_desc,
    OBJECT_SCHEMA_NAME(t.history_table_id) + N'.' + OBJECT_NAME(t.history_table_id) AS HistoryTableName
FROM sys.tables t
WHERE t.object_id = OBJECT_ID(N'SalesLT.Product');
GO
```

#### What it achieves
Turns `SalesLT.Product` into a live System-Versioned Temporal Table backed by `SalesLT.ProductHistory`. Any future `UPDATE` or `DELETE` automatically archives the previous row version into `SalesLT.ProductHistory` with exact UTC validity timestamps.

#### Key Learnings & Traps
- **Why `HIDDEN`?** Marking `ValidFrom` and `ValidTo` as `HIDDEN` keeps `SELECT * FROM SalesLT.Product` compatible with existing applications/reports; you can still explicitly select `ValidFrom, ValidTo` whenever you want to see them.
- **Why `DEFAULT` constraints are required here:** You cannot add `NOT NULL` `GENERATED ALWAYS AS ROW START/END` columns to a non-empty table without `DEFAULT` values to backfill existing rows.
- **History Table Constraints:** `SalesLT.ProductHistory` automatically mirrors the column types of `SalesLT.Product` (with a clustered index on `(ValidTo, ValidFrom)` created by SQL Server) and has **no Primary Key, Foreign Keys, or triggers**, because multiple historical versions of the same `ProductID` will live inside it.

---

### Step 8.3 — Test the Temporal / History Table Solution
**Task:** Test `INSERT`, `UPDATE`, `DELETE`, and point-in-time temporal queries against `SalesLT.Product` and `SalesLT.ProductHistory`.

#### How to do it
*(Using a dedicated test row so we don't disturb foreign keys on existing AdventureWorks products!)*
```sql
USE [AdventureWorksLT2022];
GO

-- 1. Insert a new test product
INSERT INTO SalesLT.Product (Name, ProductNumber, Color, StandardCost, ListPrice, SellStartDate)
VALUES (N'Temporal Test Bike', N'TT-BIKE-001', N'Black', 500.00, 999.00, SYSUTCDATETIME());

DECLARE @TestProductID INT = SCOPE_IDENTITY();
WAITFOR DELAY '00:00:02';

-- Capture a timestamp while ListPrice was 999.00
DECLARE @TimeWhen999 DATETIME2 = SYSUTCDATETIME();
WAITFOR DELAY '00:00:02';

-- 2. Update the product price (archives the 999.00 row into SalesLT.ProductHistory!)
UPDATE SalesLT.Product
SET ListPrice = 1299.00, Color = N'Red'
WHERE ProductID = @TestProductID;

WAITFOR DELAY '00:00:02';

-- 3. Delete the test product (archives the 1299.00 row into SalesLT.ProductHistory!)
DELETE FROM SalesLT.Product
WHERE ProductID = @TestProductID;

-- 4. Time-travel query: see the product as it existed at @TimeWhen999 (before update & delete)
SELECT ProductID, Name, Color, ListPrice, ValidFrom, ValidTo
FROM SalesLT.Product
FOR SYSTEM_TIME AS OF @TimeWhen999
WHERE ProductID = @TestProductID;
GO

-- 5. Inspect current table (0 rows for TT-BIKE-001) vs. History Table (2 historical versions!)
SELECT ProductID, Name, Color, ListPrice
FROM SalesLT.Product
WHERE ProductNumber = N'TT-BIKE-001';

SELECT ProductID, Name, Color, ListPrice, ValidFrom, ValidTo
FROM SalesLT.ProductHistory
WHERE ProductNumber = N'TT-BIKE-001'
ORDER BY ValidFrom;
GO

-- 6. Query across BOTH current + history automatically using FOR SYSTEM_TIME ALL
SELECT ProductID, Name, Color, ListPrice, ValidFrom, ValidTo
FROM SalesLT.Product
FOR SYSTEM_TIME ALL
WHERE ProductNumber = N'TT-BIKE-001'
ORDER BY ValidFrom;
GO
```

#### Key Learnings & Intentional Traps
- **Trap (`DROP TABLE` Blocked):** While `SYSTEM_VERSIONING = ON`, SQL Server intentionally blocks `DROP TABLE SalesLT.Product`, `TRUNCATE TABLE SalesLT.Product`, and direct `INSERT/UPDATE/DELETE` on `SalesLT.ProductHistory`. To drop or alter a history table, you must first run `ALTER TABLE SalesLT.Product SET (SYSTEM_VERSIONING = OFF);`.
- **UTC Timestamps:** `ValidFrom` and `ValidTo` always use **UTC** (`SYSUTCDATETIME()`), not local server time (`GETDATE()`). Keep this in mind when passing timestamps to `FOR SYSTEM_TIME AS OF`!

---

## Part 9: `TempDB` Architecture, Sizing, File Placement & Governance

### Step 9.1 — Who Can Access the `TempDB` Database?
**Question:** *Who can access the `TempDB` database?*

- **Answer:** **Every authenticated login/user** that can connect to the SQL Server instance has access to `tempdb` (in addition to SQL Server's internal engine processes).
- **Why:**
  1. Unlike user databases (where the `guest` user is disabled by default), the **`guest` database user is enabled in `tempdb`** with `CONNECT` permission—and SQL Server prohibits disabling or revoking `guest` access in `tempdb`.
  2. Every member of the **`public`** fixed database role can create local temporary tables (`#temp`), global temporary tables (`##global_temp`), and table variables (`@table`), and SQL Server automatically creates internal worktables, sort/hash spills, and row versions in `tempdb` on behalf of any session.
- **Security & Isolation Boundary:**
  - Local temporary tables (`#MyTemp`) are **session-scoped**—other users cannot read or alter your `#MyTemp` table even though both live in `tempdb`.
  - Global temporary tables (`##MyGlobalTemp`) and permanent tables explicitly created inside `tempdb` (`CREATE TABLE tempdb.dbo.Shared ...`) are visible across sessions, and **everything in `tempdb` is wiped and recreated from `model` on every SQL Server restart**.

---

### Step 9.2 — Minimizing `TempDB` Dependency When Writing SQL Queries
**Question:** *Your database users want to minimize the dependency on temporary storage (`TempDB`) when writing SQL queries. What advice would you give them?*

Give developers and report writers the following practical T-SQL and indexing rules:
1. **Create Covering & Appropriately Ordered Indexes (and Keep Statistics Up to Date):**
   - Missing indexes or stale statistics cause SQL Server to underestimate row counts, allocate too-small RAM memory grants, and **spill large `SORT` and `HASH MATCH` operators onto `tempdb` disk**. Proper composite indexes (`CREATE INDEX ... INCLUDE (...)`) satisfy `WHERE`, `JOIN`, and `ORDER BY` in memory without spilling.
2. **Avoid `SELECT *` and Unnecessary Wide / `MAX` Columns:**
   - Selecting unused columns—especially `VARCHAR(MAX)`, `NVARCHAR(MAX)`, or `VARBINARY(MAX)`—inflates estimated row width, exhausts memory grants, and forces spills into `tempdb`.
3. **Avoid Unnecessary `ORDER BY`, `DISTINCT`, `GROUP BY`, and `UNION`:**
   - Use **`UNION ALL`** instead of `UNION` whenever duplicate elimination is not required (`UNION` forces an expensive `Sort` / `Hash Aggregate` in `tempdb`).
   - Do not add `ORDER BY` inside subqueries, views, or intermediate CTEs, and avoid `DISTINCT` as a "lazy fix" for poorly written joins.
4. **Write SARGable `WHERE` Predicates:**
   - Avoid wrapping indexed columns in functions (e.g., `WHERE YEAR(OrderDate) = 2026` or `WHERE LEFT(Name, 3) = 'ABC'`), which prevents Index Seeks and forces full scans + temp sorts/hashes. Use range predicates (`OrderDate >= '2026-01-01' AND OrderDate < '2027-01-01'`) instead.
5. **Keep Transactions Short When Using `RCSI` / `SNAPSHOT` Isolation or Triggers:**
   - Long-running open transactions prevent SQL Server's **Version Store** cleanup thread in `tempdb` from purging old row versions, causing `tempdb` to bloat even when the session itself isn't creating `#temp` tables.
6. **Avoid `STATIC` / `KEYSET` Cursors and Excessively Large `#temp` Tables or `@table` Variables:**
   - `STATIC` and `KEYSET` cursors materialize full result sets in `tempdb`. Replace cursors with set-based T-SQL (or, if unavoidable, use `LOCAL FAST_FORWARD`).
   - Only materialize intermediate `#temp` tables when genuinely needed to simplify a complex multi-join plan—and never dump millions of unfiltered rows into `#temp` or `@table` variables before filtering.
7. **Batch Large DML Operations & `SELECT ... INTO`:**
   - Updating/deleting millions of rows in one giant transaction can spill sort/spool worktables and bloat the version store. Process in smaller chunks (e.g., `10,000`–`50,000` rows per batch).

---

### Step 9.3 — Set a Max `TempDB` Size on Your SQL Instance
**Task:** *Set a max `TempDB` size on your SQL instance.*

#### How to do it
First inspect the current `tempdb` file configuration in `sys.master_files` (`max_size = -1` means **Unlimited**, which risks filling the OS `C:` drive!):

```sql
USE [master];
GO

-- 1. Inspect current TempDB files, sizes, max_size, and autogrowth
SELECT
    file_id,
    name AS LogicalName,
    type_desc AS FileType,
    physical_name AS PhysicalPath,
    CAST(size * 8.0 / 1024.0 AS DECIMAL(10, 2)) AS CurrentSizeMB,
    CASE max_size
        WHEN -1 THEN N'Unlimited'
        ELSE CAST(CAST(max_size * 8.0 / 1024.0 AS DECIMAL(10, 2)) AS NVARCHAR(30)) + N' MB'
    END AS MaxSize,
    CASE
        WHEN is_percent_growth = 1 THEN CAST(growth AS NVARCHAR(10)) + N'%'
        ELSE CAST(CAST(growth * 8.0 / 1024.0 AS DECIMAL(10, 2)) AS NVARCHAR(20)) + N' MB'
    END AS AutoGrowth
FROM sys.master_files
WHERE database_id = DB_ID(N'tempdb')
ORDER BY file_id;
GO
```

Now run this dynamic script to apply a **fixed `MAXSIZE` and predictable fixed-MB `FILEGROWTH`** to every `tempdb` data and log file (e.g., `1024 MB` max per data file and `512 MB` max for `templog`—adjust `@MaxDataFileMB` / `@MaxLogFileMB` to fit your disk capacity):

```sql
USE [master];
GO

SET NOCOUNT ON;

-- Adjust limits to suit your lab/production drive capacity
DECLARE @MaxDataFileMB INT = 1024; -- Max size per TempDB data file (.mdf/.ndf)
DECLARE @MaxLogFileMB  INT = 512;  -- Max size for TempDB log file (.ldf)
DECLARE @GrowthMB      INT = 64;   -- Fixed MB growth (avoid percentage growth!)

DECLARE @LogicalName SYSNAME;
DECLARE @FileType    TINYINT;
DECLARE @CurrentMB   INT;
DECLARE @TargetMaxMB INT;
DECLARE @Sql         NVARCHAR(MAX);

DECLARE TempFileCursor CURSOR LOCAL FAST_FORWARD FOR
    SELECT
        name,
        [type],
        CEILING(size * 8.0 / 1024.0)
    FROM sys.master_files
    WHERE database_id = DB_ID(N'tempdb');

OPEN TempFileCursor;
FETCH NEXT FROM TempFileCursor INTO @LogicalName, @FileType, @CurrentMB;

WHILE @@FETCH_STATUS = 0
BEGIN
    SET @TargetMaxMB = CASE WHEN @FileType = 1 THEN @MaxLogFileMB ELSE @MaxDataFileMB END;

    -- Ensure MAXSIZE is never lower than the file's current allocated size
    IF @CurrentMB > @TargetMaxMB
        SET @TargetMaxMB = @CurrentMB;

    SET @Sql = N'ALTER DATABASE [tempdb] MODIFY FILE (' +
               N'NAME = N''' + REPLACE(@LogicalName, N'''', N'''''') + N''', ' +
               N'MAXSIZE = ' + CAST(@TargetMaxMB AS NVARCHAR(20)) + N'MB, ' +
               N'FILEGROWTH = ' + CAST(@GrowthMB AS NVARCHAR(20)) + N'MB);';

    PRINT @Sql;
    EXEC (@Sql);

    FETCH NEXT FROM TempFileCursor INTO @LogicalName, @FileType, @CurrentMB;
END

CLOSE TempFileCursor;
DEALLOCATE TempFileCursor;
GO

-- Verify updated MAXSIZE in sys.master_files
SELECT
    file_id,
    name AS LogicalName,
    type_desc AS FileType,
    CAST(size * 8.0 / 1024.0 AS DECIMAL(10, 2)) AS CurrentSizeMB,
    CAST(max_size * 8.0 / 1024.0 AS DECIMAL(10, 2)) AS MaxSizeMB,
    CAST(growth * 8.0 / 1024.0 AS DECIMAL(10, 2)) AS GrowthMB
FROM sys.master_files
WHERE database_id = DB_ID(N'tempdb')
ORDER BY file_id;
GO
```

#### What it achieves
Replaces SQL Server's dangerous default `Unlimited` (`max_size = -1`) setting with explicit upper bounds (`MAXSIZE`) and uniform `64 MB` fixed-size autogrowth so a runaway query in `tempdb` cannot fill the entire `C:` volume and crash Windows or other databases.

#### Key Learnings
- `sys.master_files` reports `size`, `max_size`, and non-percent `growth` in **8 KB pages** (`pages * 8.0 / 1024.0 = MB`).
- Always use **fixed MB `FILEGROWTH`** (not `%` growth) on `tempdb` and keep `SIZE`, `MAXSIZE`, and `FILEGROWTH` identical across all `tempdb` data files so SQL Server's proportional-fill algorithm stays balanced.

---

### Step 9.4 — Move Your Physical `TempDB` Files to `C:\Exo\Database\TempDB`
**Task:** *Move your physical `TempDB` files to the location `C:\Exo\Database\TempDB`.*

#### How to do it
1. **Create `C:\Exo\Database\TempDB` via T-SQL** (using `xp_create_subdir` guarantees `NT SERVICE\MSSQL$EXO` has NTFS permissions on the new folder):
   ```sql
   USE [master];
   GO
   EXEC master.dbo.xp_create_subdir N'C:\Exo\Database\TempDB';
   GO
   ```
   *(If you create the folder in File Explorer/PowerShell instead, ensure `NT SERVICE\MSSQL$EXO` has Full Control on `C:\Exo\Database\TempDB` before restarting SQL Server!)*

2. **Update every `tempdb` file path in `master` (`ALTER DATABASE [tempdb] MODIFY FILE`) dynamically** (handles both `tempdev`/`templog` and any extra `temp2`..`temp8` data files created by SQL Server 2025 Setup):
   ```sql
   USE [master];
   GO

   SET NOCOUNT ON;

   DECLARE @TargetFolder NVARCHAR(260) = N'C:\Exo\Database\TempDB\';
   DECLARE @LogicalName  SYSNAME;
   DECLARE @OldPath      NVARCHAR(260);
   DECLARE @FileNameOnly NVARCHAR(260);
   DECLARE @NewPath      NVARCHAR(260);
   DECLARE @Sql          NVARCHAR(MAX);

   DECLARE MoveCursor CURSOR LOCAL FAST_FORWARD FOR
       SELECT name, physical_name
       FROM sys.master_files
       WHERE database_id = DB_ID(N'tempdb');

   OPEN MoveCursor;
   FETCH NEXT FROM MoveCursor INTO @LogicalName, @OldPath;

   WHILE @@FETCH_STATUS = 0
   BEGIN
       -- Extract just the filename (e.g., tempdb.mdf, tempdb_mssql_2.ndf, templog.ldf)
       SET @FileNameOnly = RIGHT(@OldPath, CHARINDEX(N'\', REVERSE(@OldPath)) - 1);
       SET @NewPath      = @TargetFolder + @FileNameOnly;

       SET @Sql = N'ALTER DATABASE [tempdb] MODIFY FILE (' +
                  N'NAME = N''' + REPLACE(@LogicalName, N'''', N'''''') + N''', ' +
                  N'FILENAME = N''' + REPLACE(@NewPath, N'''', N'''''') + N''');';

       PRINT @Sql;
       EXEC (@Sql);

       FETCH NEXT FROM MoveCursor INTO @LogicalName, @OldPath;
   END

   CLOSE MoveCursor;
   DEALLOCATE MoveCursor;
   GO
   ```

3. **Restart the SQL Server service (`MSSQL$EXO`)** so `tempdb` is recreated at the new location:
   - In SSMS Object Explorer: right-click **`EXOPI-908\EXO`** $\rightarrow$ **Restart** (also restarts `SQLAgent$EXO` if prompted).
   - Or in an elevated PowerShell window:
     ```powershell
     Restart-Service 'MSSQL$EXO' -Force
     Start-Service 'SQLAgent$EXO'
     ```

4. **Verify active `tempdb` file locations** in both `sys.master_files` and `tempdb.sys.database_files`:
   ```sql
   SELECT
       mf.name AS LogicalName,
       mf.physical_name AS ConfiguredCatalogPath,
       df.physical_name AS ActiveTempDBPath,
       CAST(df.size * 8.0 / 1024.0 AS DECIMAL(10, 2)) AS ActiveSizeMB
   FROM sys.master_files mf
   JOIN tempdb.sys.database_files df ON mf.file_id = df.file_id
   WHERE mf.database_id = DB_ID(N'tempdb')
   ORDER BY mf.file_id;
   GO
   ```
   *(All paths should now show `C:\Exo\Database\TempDB\...`.)*

5. **Clean up orphaned files from the old directory:**
   SQL Server creates fresh `tempdb` files in `C:\Exo\Database\TempDB`, but **does not delete the old `tempdb*.mdf`/`*.ndf`/`templog.ldf` files** from `C:\Program Files\Microsoft SQL Server\MSSQL17.EXO\MSSQL\DATA\`. Once verified active in the new folder, you can safely delete the old files from the old `DATA` folder.

#### What it achieves
Relocates all `tempdb` physical data and log files into `C:\Exo\Database\TempDB` cleanly without losing configuration.

#### Key Learnings & Intentional Traps
- **Trap 1 (Service Restart Required):** `ALTER DATABASE [tempdb] MODIFY FILE` only updates `master`'s catalog (`sys.master_files`). `tempdb.sys.database_files` continues pointing to the old files until SQL Server restarts and recreates `tempdb`.
- **Trap 2 (Typos or Missing Permissions = Failed Startup!):** If `C:\Exo\Database\TempDB` does not exist or `NT SERVICE\MSSQL$EXO` lacks Modify/Full Control NTFS permissions, the SQL Server service will **fail to start** after the restart! Always verify folder creation and permissions *before* restarting.

---

### Step 9.5 — Multiple `TempDB` Files & Using `TempDB` to Speed Up Queries
**Questions:**
1. *What is the purpose of having multiple physical `TempDB` files?*
   - **Eliminates Allocation Page Latch Contention (`PFS`, `GAM`, `SGAM`):** When many concurrent sessions rapidly create, populate, and drop `#temp` tables, every allocation updates internal bitmap pages (**PFS** = Page Free Space, **GAM** = Global Allocation Map, **SGAM** = Shared Global Allocation Map). With only a single data file, threads queue up waiting on exclusive memory latches (`PAGELATCH_UP` / `PAGELATCH_EX` on pages `2:1:1`, `2:1:2`, `2:1:3`).
   - **Proportional Fill & Parallel I/O:** Creating multiple **equally sized** data files (Microsoft Setup defaults to 1 file per logical CPU up to **8 files**) gives SQL Server multiple allocation bitmaps and distributes page allocations round-robin across all files, maximizing throughput.
   - *(Note: Since SQL Server 2016+, trace flags `1117` [grow all files equally] and `1118` [uniform extents] are built-in defaults for `tempdb`, and SQL Server 2019–2025 further reduced `PFS`/`GAM`/`SGAM` contention, but multiple equal-sized files remain essential for scalable concurrency.)*

2. *If you have a resource-intensive SQL Server database, how can you use `TempDB` to make queries run faster?*
   - **Place `tempdb` on Fast Dedicated Storage (NVMe / PCIe SSD):** Isolates heavy spills, worktables, and `#temp` I/O from user database `.mdf`/`.ldf` storage so they don't compete for disk queue depth.
   - **Pre-Size Equal `tempdb` Data Files + Enable Instant File Initialization (IFI):** Prevents query stalls caused by synchronous file autogrowth and zero-initialization during workload spikes.
   - **Enable Memory-Optimized `TempDB` Metadata (`TEMPDB_METADATA_MEMORY_OPTIMIZED = ON`):** Available in SQL Server 2019–2025 Enterprise/Developer/Standard, moves `tempdb` system catalog metadata (`sys.sysobjvalues`, `sys.syscolpars`, etc.) into lock-free In-Memory OLTP tables, eliminating metadata latch bottlenecks under extreme `#temp` table churn (requires restart).
   - **Use `SORT_IN_TEMPDB = ON` During Index Builds/Rebuilds:** Offloads intermediate index sort runs from the user database's filegroup and transaction log into `tempdb`, which speeds up index maintenance and keeps user database log growth smaller.
   - **Break Up Monster Queries with Indexed `#temp` Tables:** Materializing a selective intermediate result set into a `#temp` table (and adding a `PRIMARY KEY` or non-clustered index on the join key) gives the Query Optimizer exact row-count statistics (`100%` accurate cardinality) instead of guessing poorly across 8–12 nested joins/CTEs.
   - **Enable `READ_COMMITTED_SNAPSHOT` (RCSI) on the User Database:** Uses the `tempdb` row version store so `SELECT` readers never block `UPDATE`/`DELETE` writers (and vice versa), dramatically speeding up mixed OLTP + reporting workloads.

---

### Step 9.6 — What Happens to Ongoing Transactions If `TempDB` Reaches `MaxSize`?
**Question:** *What happens to ongoing database transactions if you reach Max `TempDB` file size?*

- **Any active query or transaction that needs to allocate new pages in `tempdb` fails immediately and rolls back:**
  - If `tempdb` data files hit `MAXSIZE`: SQL Server raises **Error 1105** or **Error 1101** (*"Could not allocate space for object '...' in database 'tempdb' because the 'PRIMARY' filegroup is full."*).
  - If `tempdb` log (`templog`) hits `MAXSIZE`: SQL Server raises **Error 9002** (*"The transaction log for database 'tempdb' is full due to 'ACTIVE_TRANSACTION'."*).
- **Impact on other user database transactions:**
  - User database queries that run **purely in memory** without sorting/hashing spills, `#temp` tables, cursors, triggers, or row versioning can continue.
  - **However**, any user database write (`INSERT`/`UPDATE`/`DELETE`) on a database using **`SNAPSHOT` / `RCSI` isolation**, **triggers** (`inserted`/`deleted` tables), **MARS**, or **online index operations** also writes to `tempdb`—so those transactions **fail and roll back too**.
  - Even SSMS UI operations, monitoring scripts, and `DBCC` commands can hang or fail until the space-consuming query aborts or a DBA kills the offending SPID (`KILL <spid>`), freeing its internal `tempdb` pages.

---

### Step 9.7 — Tools to Limit `TempDB` Space Consumption for a Specific User Group
**Question:** *What tools do you have available to limit `TempDB` space consumption for a specific user group?*

Because you are running **SQL Server 2025 (`17.x`) Enterprise Developer Edition**, you have **native per-group `tempdb` space quotas** in addition to classic governance controls:

1. **SQL Server 2025 Resource Governor — Native `TempDB` Space Governance *(New in SQL Server 2025!)*:**
   - Resource Governor now supports **`GROUP_MAX_TEMPDB_DATA_MB`** and **`GROUP_MAX_TEMPDB_DATA_PERCENT`** directly on `CREATE WORKLOAD GROUP` / `ALTER WORKLOAD GROUP`.
   - Combine a **Classifier Function** (identifying the target user group, AD group `IS_MEMBER('DOMAIN\ReportingUsers')`, login, or application name) with a capped **Workload Group**.
   - If sessions in that group collectively exceed the limit (`#temp` tables, `@table` variables, spills, worktables), SQL Server aborts only that group's offending query with **`Msg 1138`** (*"Could not allocate a new page for database 'tempdb' because that would exceed the limit set for workload group '...'"*)—protecting everyone else!
   - *(Note: `GROUP_MAX_TEMPDB_DATA_MB` governs data space for user objects/worktables/spills, not `templog` or the shared global version store.)*

   **Example Configuration (Capping a `ReportingUsers` Group to `256 MB` in `TempDB`):**
   ```sql
   USE [master];
   GO

   -- 1. Create a Workload Group with a strict 256 MB TempDB cap
   IF NOT EXISTS (SELECT 1 FROM sys.resource_governor_workload_groups WHERE name = N'wg_Reporting_TempDBCapped')
   BEGIN
       CREATE WORKLOAD GROUP [wg_Reporting_TempDBCapped]
       WITH (
           GROUP_MAX_TEMPDB_DATA_MB = 256,
           REQUEST_MAX_MEMORY_GRANT_PERCENT = 15,
           MAX_DOP = 2
       )
       USING [default];
   END
   GO

   -- 2. Create a Classifier Function mapping specific logins / AD groups to that Workload Group
   CREATE OR ALTER FUNCTION dbo.fn_RG_Classifier()
   RETURNS SYSNAME
   WITH SCHEMABINDING
   AS
   BEGIN
       DECLARE @GroupName SYSNAME = N'default';

       IF SUSER_SNAME() IN (N'ReportUser', N'John')
          OR IS_MEMBER(N'DOMAIN\ReportingUsers') = 1
       BEGIN
           SET @GroupName = N'wg_Reporting_TempDBCapped';
       END

       RETURN @GroupName;
   END;
   GO

   -- 3. Register the Classifier Function and enable Resource Governor
   ALTER RESOURCE GOVERNOR WITH (CLASSIFIER_FUNCTION = dbo.fn_RG_Classifier);
   ALTER RESOURCE GOVERNOR RECONFIGURE;
   GO

   -- 4. Monitor TempDB usage & quota violations per Workload Group
   SELECT
       wg.group_id,
       wg.name,
       cfg.group_max_tempdb_data_mb,
       CAST(wg.tempdb_data_space_kb / 1024.0 AS DECIMAL(10, 2)) AS CurrentTempDBUsedMB,
       wg.total_tempdb_data_limit_violation_count AS ViolationCount
   FROM sys.dm_resource_governor_workload_groups wg
   JOIN sys.resource_governor_workload_groups cfg ON wg.group_id = cfg.group_id;
   GO
   ```

2. **Classic Resource Governor Controls (Pre-2025 & Complementary Caps):**
   - `REQUEST_MAX_MEMORY_GRANT_PERCENT` and `MAX_DOP` limit how aggressively a user group can run parallel sorts/hashes.
   - `REQUEST_MAX_CPU_TIME_SEC` (for runaway queries).

3. **Query Governor Cost Limit (`sp_configure 'query governor cost limit'` / `SET QUERY_GOVERNOR_COST_LIMIT`):**
   - Prevents queries whose estimated execution cost exceeds a threshold from even starting (useful for blocking accidental Cartesian-product reporting queries before they spill to `tempdb`).

4. **Automated DMV Watchdog Job (`sys.dm_db_session_space_usage` + `sys.dm_db_task_space_usage`):**
   - A scheduled SQL Agent job (every 30–60 seconds) checks `tempdb` MB allocated per login/group; if a session in a restricted group exceeds a threshold, it logs the query, emails the DBA, and optionally runs `KILL <spid>`. *(Essential on Standard Edition or older SQL versions where Resource Governor isn't available or lacks `GROUP_MAX_TEMPDB_DATA_MB`.)*

---

## Part 10: IT-Revision Compliance Report — Unplanned Restarts & Recovery Time (12-Month Audit)

### Step 10.1 — Where to Look & Default Setup Limitations
**Assignment Questions:**
- *The internal IT-revision wants a report that goes 12 months back.*
- *The report must include how many times the SQL production instance was restarted outside the monthly service window, plus how long (seconds) it took before the user databases were online again.*
- *Where would you look for this information?*
- *Can you build such a report based on your default SQL Server setup?*

#### 1. Where Would You Look for This Information?
| Source | What It Contains | Retention on Default Setup |
| :--- | :--- | :--- |
| **SQL Server Error Log (`ERRORLOG` .. `ERRORLOG.6`)** | Exact startup timestamp (`SQL Server is starting...`), each database's startup (`Starting up database '...'`), and `Recovery is complete...` / `SQL Server is now ready for client connections.` (allowing exact **seconds-to-online** calculation). | **Only 7 files total** (1 current + 6 archived). Every restart or `sp_cycle_errorlog` deletes the oldest file! |
| **Windows Event Logs (`System` & `Application`)** | `System`: Event ID `6005`/`6006`/`6008`/`1074`/`41` (OS reboots/crashes) & `7036` (SQL service stop/start). `Application`: `MSSQLSERVER` / `MSSQL$EXO` startup & recovery messages. | **Default 20 MB circular overwrite** (`Overwrite events as needed`); busy servers overwrite within weeks/months unless increased or forwarded. |
| **SQL Server Default Trace (`sys.fn_trace_gettable`)** | `Audit Server Starts And Stops` (`EventClass = 18`). | **Only 5 x 20 MB = 100 MB** rolling files—often overwrites in days. |
| **`system_health` Extended Events** | Recent ring/rollover `.xel` diagnostics. | **Only 4 x 5 MB = 20 MB** rolling files. |
| **DMVs (`sys.dm_os_sys_info` / `tempdb` `create_date`)** | Only the **single most recent** `sqlserver_start_time`. | No history at all. |
| **Central SIEM / Monitoring / Custom Audit Table** | Long-term forwarded logs (Splunk, Sentinel, SCOM, Redgate) or a DBA startup table populated on boot. | **12–36+ months** (if configured!). |

#### 2. Can You Build This 12-Month Report Based on a *Default* SQL Server Setup?
- **No — Not reliably!** (This is an **intentional architectural limitation / audit gap** in a default SQL Server installation.)
- **Why a default setup fails a 12-month audit:**
  1. **Only 6 Archived Error Logs (`NumErrorLogs = 6`):** Every restart rotates `ERRORLOG` $\rightarrow$ `ERRORLOG.1` ... and permanently deletes `ERRORLOG.6`. With 12 monthly patching windows per year *plus* any unplanned crashes or configuration restarts, **more than 7 restarts occur in 12 months**, so the oldest logs from 6–12 months ago are already gone!
  2. **Default Trace (`100 MB`) and Default Windows Event Logs (`20 MB`) roll over** long before 12 months on an active production server.
  3. **No Built-in "Service Window" Metadata:** SQL Server does not store your company's monthly maintenance window calendar; the DBA must define that window rule in the report logic.

---

### Step 10.2 — Audit Script (Across All Available Logs) & Permanent Remediation
Below is a **T-SQL audit script** that scans **every currently available `ERRORLOG` archive** via `xp_enumerrorlogs` + `xp_readerrorlog`, computes how many seconds it took from SQL Server startup until recovery completed (`Recovery is complete`), classifies each restart against a configurable monthly service window (example: **3rd Sunday of the month, 02:00–06:00**), and **explicitly reports the actual date coverage** so IT-revision sees whether 12 full months of logs exist yet:

```sql
USE [master];
GO

SET NOCOUNT ON;

-- ============================================================================
-- 1. Enumerate all available SQL Server Error Log archives
-- ============================================================================
IF OBJECT_ID(N'tempdb..#ErrorLogArchives') IS NOT NULL DROP TABLE #ErrorLogArchives;
CREATE TABLE #ErrorLogArchives (
    ArchiveNo   INT,
    LogDate     NVARCHAR(50),
    LogSizeByte BIGINT
);
INSERT INTO #ErrorLogArchives
EXEC master.dbo.xp_enumerrorlogs;

IF OBJECT_ID(N'tempdb..#BootLines') IS NOT NULL DROP TABLE #BootLines;
CREATE TABLE #BootLines (
    ArchiveNo   INT,
    LogDate     DATETIME2(3),
    ProcessInfo NVARCHAR(50),
    LogText     NVARCHAR(4000)
);

DECLARE @ArchiveNo INT;
DECLARE @TmpLog TABLE (LogDate DATETIME2(3), ProcessInfo NVARCHAR(50), LogText NVARCHAR(4000));

DECLARE ArchiveCursor CURSOR LOCAL FAST_FORWARD FOR
    SELECT ArchiveNo FROM #ErrorLogArchives ORDER BY ArchiveNo ASC;

OPEN ArchiveCursor;
FETCH NEXT FROM ArchiveCursor INTO @ArchiveNo;

WHILE @@FETCH_STATUS = 0
BEGIN
    DELETE FROM @TmpLog;
    INSERT INTO @TmpLog
    EXEC master.dbo.xp_readerrorlog @ArchiveNo, 1, N'SQL Server is starting';

    INSERT INTO @TmpLog
    EXEC master.dbo.xp_readerrorlog @ArchiveNo, 1, N'Recovery is complete';

    INSERT INTO @TmpLog
    EXEC master.dbo.xp_readerrorlog @ArchiveNo, 1, N'SQL Server is now ready for client connections';

    INSERT INTO #BootLines (ArchiveNo, LogDate, ProcessInfo, LogText)
    SELECT @ArchiveNo, LogDate, ProcessInfo, LogText
    FROM @TmpLog;

    FETCH NEXT FROM ArchiveCursor INTO @ArchiveNo;
END

CLOSE ArchiveCursor;
DEALLOCATE ArchiveCursor;

-- ============================================================================
-- 2. Summarize each instance startup, recovery duration (seconds), & service window
--    Example Monthly Service Window: 3rd Sunday of the month between 02:00 and 06:00
-- ============================================================================
;WITH RestartSummary AS (
    SELECT
        ArchiveNo,
        MIN(CASE WHEN LogText LIKE N'SQL Server is starting%' THEN LogDate END) AS InstanceStartTime,
        MAX(CASE WHEN LogText LIKE N'Recovery is complete%' THEN LogDate END)   AS DatabasesOnlineTime,
        MAX(CASE WHEN LogText LIKE N'SQL Server is now ready%' THEN LogDate END) AS ReadyForConnectionsTime
    FROM #BootLines
    GROUP BY ArchiveNo
    HAVING MIN(CASE WHEN LogText LIKE N'SQL Server is starting%' THEN LogDate END) IS NOT NULL
),
WindowClassified AS (
    SELECT
        ArchiveNo,
        InstanceStartTime,
        COALESCE(DatabasesOnlineTime, ReadyForConnectionsTime) AS OnlineTime,
        DATEDIFF(SECOND, InstanceStartTime, COALESCE(DatabasesOnlineTime, ReadyForConnectionsTime)) AS RecoveryDurationSeconds,
        -- Check Monthly Service Window (3rd Sunday: day 15..21, Sunday, 02:00-06:00)
        CASE
            WHEN DATENAME(WEEKDAY, InstanceStartTime) = N'Sunday'
             AND DAY(InstanceStartTime) BETWEEN 15 AND 21
             AND DATEPART(HOUR, InstanceStartTime) >= 2
             AND DATEPART(HOUR, InstanceStartTime) < 6
            THEN N'Inside Service Window'
            ELSE N'OUTSIDE Service Window (Unplanned / Ad-Hoc)'
        END AS ServiceWindowStatus
    FROM RestartSummary
)
SELECT
    ArchiveNo,
    InstanceStartTime,
    OnlineTime,
    RecoveryDurationSeconds,
    ServiceWindowStatus
FROM WindowClassified
WHERE InstanceStartTime >= DATEADD(MONTH, -12, GETDATE())
ORDER BY InstanceStartTime DESC;

-- Coverage Warning for IT-Revision
SELECT
    COUNT(*) AS AvailableErrorLogFiles,
    MIN(LogDate) AS OldestRestartRecorded,
    MAX(LogDate) AS LatestEventRecorded,
    CASE
        WHEN MIN(LogDate) > DATEADD(MONTH, -12, GETDATE())
        THEN N'WARNING: Default SQL setup only retains limited ERRORLOG files. Full 12-month history is NOT available!'
        ELSE N'OK: Full 12-month window covered.'
    END AS AuditCoverageStatus
FROM #BootLines;
GO
```

#### Permanent Fix Going Forward (Make Future 12-Month Audits Possible!)
1. **Increase SQL Server Error Log Retention from `6` to `99` files:**
   ```sql
   USE [master];
   GO
   -- Increase retained ERRORLOG archives from default 6 to 99
   EXEC xp_instance_regwrite
       N'HKEY_LOCAL_MACHINE',
       N'Software\Microsoft\MSSQLServer\MSSQLServer',
       N'NumErrorLogs',
       REG_DWORD,
       99;
   GO
   ```
2. **Create a Persistent Startup Audit Procedure (`sp_procoption`)** that logs every boot and recovery time into a permanent DBA table in `msdb` (or a dedicated `DBA_Admin` database) so restarts are never lost to log rollover:
   ```sql
   USE [msdb];
   GO

   IF OBJECT_ID(N'dbo.DBA_InstanceRestartAudit', N'U') IS NULL
   BEGIN
       CREATE TABLE dbo.DBA_InstanceRestartAudit (
           AuditID                 INT IDENTITY(1,1) PRIMARY KEY,
           ServerName              SYSNAME        NOT NULL DEFAULT @@SERVERNAME,
           InstanceStartTime       DATETIME2(3)   NOT NULL,
           LoggedAt                DATETIME2(3)   NOT NULL DEFAULT SYSDATETIME(),
           RecoveryDurationSeconds INT            NULL
       );
   END
   GO

   USE [master];
   GO
   CREATE OR ALTER PROCEDURE dbo.usp_LogInstanceStartup
   AS
   BEGIN
       SET NOCOUNT ON;
       -- Wait briefly so user databases finish recovery before capturing completion time
       WAITFOR DELAY '00:00:10';

       DECLARE @StartTime DATETIME2(3) = (SELECT sqlserver_start_time FROM sys.dm_os_sys_info);
       DECLARE @Log TABLE (LogDate DATETIME2(3), ProcessInfo NVARCHAR(50), LogText NVARCHAR(4000));
       INSERT INTO @Log EXEC master.dbo.xp_readerrorlog 0, 1, N'Recovery is complete';

       DECLARE @OnlineTime DATETIME2(3) = ISNULL((SELECT MAX(LogDate) FROM @Log), SYSDATETIME());

       INSERT INTO msdb.dbo.DBA_InstanceRestartAudit (InstanceStartTime, RecoveryDurationSeconds)
       VALUES (@StartTime, DATEDIFF(SECOND, @StartTime, @OnlineTime));
   END;
   GO

   -- Register procedure to execute automatically on every SQL Server startup
   EXEC sp_procoption
       @ProcName    = N'dbo.usp_LogInstanceStartup',
       @OptionName  = 'startup',
       @OptionValue = 'true';
   GO
   ```

---

## Part 11: `DatabaseMail.Notification` (Advanced) — DBA Email Standards, Process `KILL` Alerts, Rapid `TempDB` Growth & `TempDB` Shrink

*(Uses `Papercut_Local_Profile` and `dba@anywhere.example` configured in Part 5, plus `msdb.dbo.DBA_TraceWatermark` from Part 6.)*

### Step 11.1 — What Information Should Always Be Included in an Email Notification to the DBA?
**Question:** *What information would you always include in an email notification to the DBA?*

Every automated DBA alert email should be **self-contained and immediately actionable** without forcing the DBA to log in just to figure out *what*, *where*, or *who*:
1. **Severity Tag & Clear Subject Line:** Prefix with `[CRITICAL]`, `[WARNING]`, `[AUDIT]`, or `[INFO]` + short issue summary + `@@SERVERNAME` (enables inbox filtering and on-call paging rules).
2. **Environment / Instance Identification:** Hostname, SQL Instance (`@@SERVERNAME`), and Environment label (Prod/Test/Lab) so a Lab spike doesn't wake up Production on-call.
3. **Exact Timestamp:** Local server time (and/or UTC) of *when the event occurred* vs. *when the alert fired*.
4. **Affected Target / Object:** Database name, logical/physical filename, SPID, or Job name.
5. **Identity & Client Origin ("Who & From Where"):**
   - **Both** `EffectiveLogin` (`LoginName` / `server_principal_name`) **and** `OriginalLogin` (`SessionLoginName` / `ORIGINAL_LOGIN()`) to expose `EXECUTE AS` impersonation.
   - `HostName` (workstation/app server) and `ApplicationName` (SSMS, `sqlcmd`, service name).
6. **Quantified Metrics, Deltas & Thresholds:** Exact numbers (`Previous MB -> Current MB`, `Delta MB / %`, `MaxSize MB`, `% of Max`), not vague text like *"TempDB grew"*.
7. **Verbatim Statement / Error Context:** Exact T-SQL command (`KILL 61`, `DBCC SHRINKFILE`, or top consuming query text) or Error Number / Severity / State.
8. **Immediate Triage Hint / Next Action:** A short one-line DBA hint (e.g., *"Inspect `sys.dm_db_session_space_usage` for SPID 64"*).

---

### Step 11.2 — Send HTML/CSS Mail If Anyone Kills a SQL Server Process (`Alert_ProcessKilled`) + Test
**Task:** *Send mail if anyone kills a SQL Server process. Test the solution.*

#### Why Extended Events (Not Default Trace)?
SQL Server's **Default Trace** does *not* log normal `KILL <spid>` T-SQL commands. The cleanest, lightweight way to capture every `KILL` command—including who ran it, from which workstation/app, against which target, and whether it succeeded—is a persistent **Extended Events** session (`DBA_ProcessTermination_Monitor`) paired with a **SQL Agent job** (`Alert_ProcessKilled`) using a watermark in `msdb.dbo.DBA_TraceWatermark`.

> [!NOTE]
> **Avoiding Self-Triggering Loops:** Never name the Extended Event session `*KILL*` or filter broadly on `%KILL%` without tightening the statement match—otherwise the monitoring job's own SQL text mentioning `KILL` could match its own filter! Below, we name the session `DBA_ProcessTermination_Monitor`, use `sqlserver.sql_statement_completed` (with `MAX_DISPATCH_LATENCY = 1 SECONDS` for near-instant lab testing), and validate `LTRIM(StatementText) LIKE N'KILL [0-9]%' OR LTRIM(StatementText) LIKE N'KILL STATS JOB%'` in T-SQL.

#### How to do it
1. **Create & start the Extended Events session and add the watermark key:**
   ```sql
   USE [master];
   GO

   -- Create/recreate Extended Event session storing .xel files in C:\Exo\Database
   IF EXISTS (SELECT 1 FROM sys.server_event_sessions WHERE name = N'DBA_ProcessTermination_Monitor')
       DROP EVENT SESSION [DBA_ProcessTermination_Monitor] ON SERVER;
   GO

   CREATE EVENT SESSION [DBA_ProcessTermination_Monitor] ON SERVER
   ADD EVENT sqlserver.sql_statement_completed (
       ACTION (
           sqlserver.server_principal_name,
           sqlserver.session_nt_username,
           sqlserver.client_hostname,
           sqlserver.client_app_name,
           sqlserver.database_name,
           sqlserver.session_id,
           sqlserver.sql_text
       )
       WHERE (
           sqlserver.like_i_sql_unicode_string(sqlserver.sql_text, N'%KILL %')
       )
   )
   ADD TARGET package0.event_file (
       SET filename = N'C:\Exo\Database\DBA_ProcessTermination_Monitor.xel',
           max_file_size = 10,
           max_rollover_files = 3
   )
   WITH (
       MAX_MEMORY = 4096 KB,
       EVENT_RETENTION_MODE = ALLOW_SINGLE_EVENT_LOSS,
       MAX_DISPATCH_LATENCY = 1 SECONDS,
       STARTUP_STATE = ON
   );
   GO

   ALTER EVENT SESSION [DBA_ProcessTermination_Monitor] ON SERVER STATE = START;
   GO

   -- Register UTC watermark in msdb.dbo.DBA_TraceWatermark (created in Part 6)
   USE [msdb];
   GO
   IF OBJECT_ID(N'dbo.DBA_TraceWatermark', N'U') IS NULL
   BEGIN
       CREATE TABLE dbo.DBA_TraceWatermark (
           CheckKey      VARCHAR(50) NOT NULL PRIMARY KEY,
           LastEventTime DATETIME2(3) NOT NULL
       );
   END

   IF NOT EXISTS (SELECT 1 FROM dbo.DBA_TraceWatermark WHERE CheckKey = 'KILL_MONITOR_UTC')
   BEGIN
       INSERT INTO dbo.DBA_TraceWatermark (CheckKey, LastEventTime)
       VALUES ('KILL_MONITOR_UTC', DATEADD(SECOND, -5, SYSUTCDATETIME()));
   END
   GO
   ```

2. **Create the SQL Agent Job `Alert_ProcessKilled`:**
   ```sql
   USE [msdb];
   GO

   IF EXISTS (SELECT 1 FROM msdb.dbo.sysjobs WHERE name = N'Alert_ProcessKilled')
       EXEC msdb.dbo.sp_delete_job @job_name = N'Alert_ProcessKilled', @delete_unused_schedule = 1;
   GO

   EXEC dbo.sp_add_job
       @job_name    = N'Alert_ProcessKilled',
       @enabled     = 1,
       @description = N'Checks Extended Events for KILL process commands and sends an HTML/CSS alert email to the DBA.';
   GO

   EXEC dbo.sp_add_jobstep
       @job_name      = N'Alert_ProcessKilled',
       @step_name     = N'Check XE for KILL Commands and Notify',
       @subsystem     = N'TSQL',
       @database_name = N'msdb',
       @command       = N'
   SET NOCOUNT ON;
   SET QUOTED_IDENTIFIER ON; -- Required for XML .value() methods inside SQL Agent T-SQL steps!

   DECLARE @LastUtc DATETIME2(3);
   SELECT @LastUtc = LastEventTime
   FROM msdb.dbo.DBA_TraceWatermark
   WHERE CheckKey = ''KILL_MONITOR_UTC'';

   IF @LastUtc IS NULL SET @LastUtc = DATEADD(MINUTE, -10, SYSUTCDATETIME());

   DECLARE @UtcOffsetMinutes INT = DATEDIFF(MINUTE, GETUTCDATE(), GETDATE());

   IF OBJECT_ID(N''tempdb..#KillEvents'') IS NOT NULL DROP TABLE #KillEvents;

   ;WITH RawEvents AS (
       SELECT CAST(event_data AS XML) AS x
       FROM sys.fn_xe_file_target_read_file(
           N''C:\Exo\Database\DBA_ProcessTermination_Monitor*.xel'',
           NULL, NULL, NULL
       )
   ),
   Parsed AS (
       SELECT
           x.value(''(event/@timestamp)[1]'', ''DATETIME2(3)'')                                AS EventTimeUtc,
           ISNULL(x.value(''(event/action[@name="server_principal_name"]/value)[1]'', ''NVARCHAR(128)''), N''-'') AS ExecutedByLogin,
           ISNULL(x.value(''(event/action[@name="session_nt_username"]/value)[1]'', ''NVARCHAR(128)''), N''-'')   AS WindowsUser,
           ISNULL(x.value(''(event/action[@name="client_hostname"]/value)[1]'', ''NVARCHAR(128)''), N''-'')       AS HostName,
           ISNULL(x.value(''(event/action[@name="client_app_name"]/value)[1]'', ''NVARCHAR(256)''), N''-'')       AS ApplicationName,
           ISNULL(x.value(''(event/action[@name="database_name"]/value)[1]'', ''SYSNAME''), N''master'')           AS DatabaseContext,
           x.value(''(event/action[@name="session_id"]/value)[1]'', ''INT'')                                       AS KillerSPID,
           ISNULL(x.value(''(event/data[@name="result"]/text)[1]'', ''NVARCHAR(64)''), N''OK'')                   AS ResultStatus,
           LTRIM(RTRIM(ISNULL(
               x.value(''(event/data[@name="statement"]/value)[1]'', ''NVARCHAR(MAX)''),
               x.value(''(event/action[@name="sql_text"]/value)[1]'', ''NVARCHAR(MAX)'')
           ))) AS StatementText
       FROM RawEvents
   )
   SELECT
       EventTimeUtc,
       DATEADD(MINUTE, @UtcOffsetMinutes, EventTimeUtc) AS EventTimeLocal,
       ExecutedByLogin,
       WindowsUser,
       HostName,
       ApplicationName,
       DatabaseContext,
       KillerSPID,
       ResultStatus,
       LEFT(StatementText, 400) AS StatementText
   INTO #KillEvents
   FROM Parsed
   WHERE EventTimeUtc > @LastUtc
     AND (
           StatementText LIKE N''KILL [0-9]%''
        OR StatementText LIKE N''KILL STATS JOB%''
     );

   IF EXISTS (SELECT 1 FROM #KillEvents)
   BEGIN
       DECLARE @TableRows NVARCHAR(MAX);
       DECLARE @HtmlBody  NVARCHAR(MAX);
       DECLARE @Subject   NVARCHAR(255) = N''[WARNING] SQL Process KILL Executed on '' + @@SERVERNAME;

       SELECT @TableRows = CAST((
           SELECT
               td = CONVERT(NVARCHAR(23), EventTimeLocal, 121), N'''',
               td = ExecutedByLogin,                            N'''',
               td = WindowsUser,                                N'''',
               td = CAST(KillerSPID AS NVARCHAR(15)),           N'''',
               td = HostName,                                   N'''',
               td = ApplicationName,                            N'''',
               td = DatabaseContext,                            N'''',
               td = ResultStatus,                               N'''',
               td = StatementText
           FROM #KillEvents
           ORDER BY EventTimeUtc ASC
           FOR XML PATH(''tr''), TYPE
       ) AS NVARCHAR(MAX));

       SET @HtmlBody = N''
       <html>
       <head>
           <style>
               body { font-family: Segoe UI, Arial, sans-serif; color: #1f2937; background-color: #f3f4f6; margin: 0; padding: 20px; }
               .card { background: #ffffff; border: 1px solid #d1d5db; border-radius: 8px; padding: 20px; max-width: 1100px; }
               h2 { color: #b45309; margin-top: 0; }
               .meta { font-size: 13px; color: #4b5563; margin-bottom: 14px; }
               table { border-collapse: collapse; width: 100%; font-size: 13px; }
               th { background-color: #92400e; color: #ffffff; text-align: left; padding: 10px 12px; border: 1px solid #78350f; }
               td { padding: 8px 12px; border: 1px solid #e5e7eb; vertical-align: top; }
               tr:nth-child(even) td { background-color: #fffbeb; }
               .hint { margin-top: 14px; font-size: 12px; color: #6b7280; }
           </style>
       </head>
       <body>
           <div class="card">
               <h2>SQL Server Process Termination (KILL) Alert</h2>
               <div class="meta">
                   <strong>Server:</strong> '' + @@SERVERNAME + N'' &nbsp;|&nbsp;
                   <strong>Alert Time:</strong> '' + CONVERT(NVARCHAR(23), GETDATE(), 121) + N''
               </div>
               <table>
                   <thead>
                       <tr>
                           <th>Event Time (Local)</th>
                           <th>SQL Login</th>
                           <th>Windows User</th>
                           <th>Caller SPID</th>
                           <th>Host</th>
                           <th>Application</th>
                           <th>DB Context</th>
                           <th>Result</th>
                           <th>Command Executed</th>
                       </tr>
                   </thead>
                   <tbody>'' + ISNULL(@TableRows, N'''') + N''</tbody>
               </table>
               <div class="hint">Next Action: Verify with the operator whether this termination was planned and check for long-running rollbacks via <code>KILL &lt;spid&gt; WITH STATUSONLY</code>.</div>
           </div>
       </body>
       </html>'';

       EXEC msdb.dbo.sp_send_dbmail
           @profile_name = N''Papercut_Local_Profile'',
           @recipients   = N''dba@anywhere.example'',
           @subject      = @Subject,
           @body         = @HtmlBody,
           @body_format  = N''HTML'',
           @importance   = N''HIGH'';

       UPDATE msdb.dbo.DBA_TraceWatermark
       SET LastEventTime = (SELECT MAX(EventTimeUtc) FROM #KillEvents)
       WHERE CheckKey = ''KILL_MONITOR_UTC'';
   END
   ';
   GO

   EXEC dbo.sp_add_jobserver
       @job_name    = N'Alert_ProcessKilled',
       @server_name = N'(local)';
   GO
   ```

#### Testing `Alert_ProcessKilled`
1. Open a **second query tab (Tab 2)** in SSMS and run:
   ```sql
   SELECT @@SPID AS VictimSPID; -- Note the exact SPID number printed (e.g., 85)
   WAITFOR DELAY '00:05:00';
   ```
2. In **Tab 1**, kill that **exact** SPID (replace `<VictimSPID>` with the number printed in Tab 2!), wait 2 seconds for the XE buffer to flush, and run the job:
   ```sql
   KILL <VictimSPID>; -- e.g. KILL 85;
   WAITFOR DELAY '00:00:02';
   EXEC msdb.dbo.sp_start_job @job_name = N'Alert_ProcessKilled';
   GO
   ```
3. Check **Papercut SMTP** (and `msdb.dbo.sysmail_allitems`): you should receive `[WARNING] SQL Process KILL Executed on EXOPI-908\EXO` (your server name) showing the exact `SQL Login`, `Host`, `Application`, `Result` (`OK`), and `KILL <VictimSPID>` command in a styled HTML table.

#### Key Learnings & Traps
- **Trap 1 (SQL Server Agent Defaults to `QUOTED_IDENTIFIER OFF`):** T-SQL job steps executed by SQL Server Agent run with `SET QUOTED_IDENTIFIER OFF` by default. Any query using XML data type methods (`.value()`, `.nodes()`) with `SELECT ... INTO` or DML fails with **Error 1934** unless you explicitly include `SET QUOTED_IDENTIFIER ON;` at the top of the job step.
- **Trap 2 (Failed `KILL` vs. Successful `KILL`):** `sqlserver.sql_statement_completed` only fires when `KILL <spid>` targets an active SPID and succeeds (if you mistype a nonexistent SPID and hit `Msg 6106`, `sql_statement_completed` will not fire).

---

### Step 11.3 — Send HTML/CSS Mail If `TempDB` Grows Rapidly (`Alert_TempDB_RapidGrowth`)
**Task:** *Send mail if TempDB database grows rapidly. I know! Define rapidly. But try to come up with a solution anyway. Ideally you want to be notified before database end users tell you that query responses are slow.*

#### How Do We Define "Rapidly" — And Catch It *Before* Users Notice Slowness?
Relying solely on physical disk autogrowth is often *too late* if `tempdb` was pre-sized large (users already hit I/O saturation or wait for memory/tempdb allocations before the file grows). A proactive DBA monitor defines "rapid growth" using **three complementary signals** sampled every 1 minute:
1. **Rapid Physical File Growth Rate:** Total allocated `tempdb` size increased by **`>= 128 MB`** OR **`>= 25%`** within a **5-minute** rolling window.
2. **Autogrowth Burst Detection (Default Trace `EventClass IN (92, 93)`):** `tempdb` experienced **`>= 2` physical auto-grow events** (Data or Log) within 5 minutes (frequent small autogrowths cause I/O stalls and immediately slow down user queries!).
3. **Proactive Internal Space Pressure (Early Warning):** Active internal `tempdb` page consumption (`user_object_reserved` + `internal_object_reserved` + `version_store_reserved`) exceeds **`70%`** of current allocated `tempdb` space (or **`70%`** of configured `MAXSIZE`)—alerting the DBA *while* free pages remain and *before* autogrowth stalls or `Error 1105` hit end users!

And crucially, when an alert fires, the email automatically includes a **Top 5 `TempDB` Space-Consuming Sessions** table (`sys.dm_db_session_space_usage` + `sys.dm_db_task_space_usage` + `sys.dm_exec_sql_text`) so the DBA can identify the offending query immediately.

#### How to do it
1. **Create the snapshot & cooldown tracking table in `msdb`:**
   ```sql
   USE [msdb];
   GO

   IF OBJECT_ID(N'dbo.DBA_TempDB_GrowthHistory', N'U') IS NULL
   BEGIN
       CREATE TABLE dbo.DBA_TempDB_GrowthHistory (
           SampleID          INT IDENTITY(1,1) PRIMARY KEY,
           SampleTime        DATETIME2(3)   NOT NULL DEFAULT SYSDATETIME(),
           AllocatedSizeMB   DECIMAL(12, 2) NOT NULL,
           InternalUsedMB    DECIMAL(12, 2) NOT NULL,
           ConfiguredMaxMB   DECIMAL(12, 2) NULL,
           AlertSent         BIT            NOT NULL DEFAULT 0
       );
   END
   GO
   ```

2. **Create the SQL Agent Job `Alert_TempDB_RapidGrowth` (with a 1-minute schedule):**
   ```sql
   USE [msdb];
   GO

   IF EXISTS (SELECT 1 FROM msdb.dbo.sysjobs WHERE name = N'Alert_TempDB_RapidGrowth')
       EXEC msdb.dbo.sp_delete_job @job_name = N'Alert_TempDB_RapidGrowth', @delete_unused_schedule = 1;
   GO

   EXEC dbo.sp_add_job
       @job_name    = N'Alert_TempDB_RapidGrowth',
       @enabled     = 1,
       @description = N'Detects rapid TempDB physical growth, autogrowth bursts, or high internal space pressure and emails top consuming sessions.';
   GO

   EXEC dbo.sp_add_jobstep
       @job_name      = N'Alert_TempDB_RapidGrowth',
       @step_name     = N'Evaluate TempDB Growth and Send HTML Alert',
       @subsystem     = N'TSQL',
       @database_name = N'msdb',
       @command       = N'
   SET NOCOUNT ON;
   SET QUOTED_IDENTIFIER ON;

   -- ============================================================================
   -- CONFIGURABLE "RAPID GROWTH" THRESHOLDS
   -- ============================================================================
   DECLARE @WindowMinutes      INT           = 5;     -- Lookback window
   DECLARE @RapidGrowthMB      DECIMAL(12,2) = 128.0; -- >= 128 MB jump in 5 min
   DECLARE @RapidGrowthPct     DECIMAL(6,2)  = 25.0;  -- OR >= 25% jump in 5 min
   DECLARE @AutoGrowBurstCount INT           = 2;     -- OR >= 2 physical auto-grows in 5 min
   DECLARE @EarlyWarnUsedPct   DECIMAL(6,2)  = 70.0;  -- Early warning at >= 70% internal usage
   DECLARE @CooldownMinutes    INT           = 5;     -- Minimum minutes between repeat alerts

   DECLARE @Now DATETIME2(3) = SYSDATETIME();

   -- 1. Measure current TempDB allocated size, configured MaxSize, and internal used pages
   DECLARE @CurrentAllocatedMB DECIMAL(12,2);
   DECLARE @ConfiguredMaxMB    DECIMAL(12,2);
   DECLARE @InternalUsedMB     DECIMAL(12,2);
   DECLARE @UserObjMB          DECIMAL(12,2);
   DECLARE @InternalObjMB      DECIMAL(12,2);
   DECLARE @VersionStoreMB     DECIMAL(12,2);

   SELECT
       @CurrentAllocatedMB = SUM(CAST(size AS BIGINT)) * 8.0 / 1024.0,
       @ConfiguredMaxMB    = CASE WHEN MIN(max_size) = -1 THEN NULL
                                  ELSE SUM(CAST(max_size AS BIGINT)) * 8.0 / 1024.0 END
   FROM sys.master_files
   WHERE database_id = DB_ID(N''tempdb'');

   SELECT
       @UserObjMB      = SUM(CAST(user_object_reserved_page_count AS BIGINT)) * 8.0 / 1024.0,
       @InternalObjMB  = SUM(CAST(internal_object_reserved_page_count AS BIGINT)) * 8.0 / 1024.0,
       @VersionStoreMB = SUM(CAST(version_store_reserved_page_count AS BIGINT)) * 8.0 / 1024.0,
       @InternalUsedMB = SUM(CAST(user_object_reserved_page_count
                                + internal_object_reserved_page_count
                                + version_store_reserved_page_count AS BIGINT)) * 8.0 / 1024.0
   FROM tempdb.sys.dm_db_file_space_usage;

   -- 2. Look up baseline size ~@WindowMinutes ago
   DECLARE @BaselineSizeMB DECIMAL(12,2);
   SELECT TOP (1) @BaselineSizeMB = AllocatedSizeMB
   FROM msdb.dbo.DBA_TempDB_GrowthHistory
   WHERE SampleTime >= DATEADD(MINUTE, -@WindowMinutes, @Now)
   ORDER BY SampleTime ASC;

   IF @BaselineSizeMB IS NULL SET @BaselineSizeMB = @CurrentAllocatedMB;

   DECLARE @GrowthMB  DECIMAL(12,2) = @CurrentAllocatedMB - @BaselineSizeMB;
   DECLARE @GrowthPct DECIMAL(8,2)  = CASE WHEN @BaselineSizeMB > 0
                                           THEN (@GrowthMB / @BaselineSizeMB) * 100.0
                                           ELSE 0 END;
   DECLARE @UsedPct   DECIMAL(8,2)  = CASE WHEN @CurrentAllocatedMB > 0
                                           THEN (@InternalUsedMB / @CurrentAllocatedMB) * 100.0
                                           ELSE 0 END;

   -- 3. Check Default Trace for recent TempDB Auto-Grow events (EventClass 92 = Data, 93 = Log)
   DECLARE @AutoGrowCount INT = 0;
   DECLARE @AutoGrowMB    DECIMAL(12,2) = 0;
   DECLARE @TracePath     NVARCHAR(260) = (SELECT [path] FROM sys.traces WHERE is_default = 1);

   IF @TracePath IS NOT NULL
   BEGIN
       SELECT
           @AutoGrowCount = COUNT(*),
           @AutoGrowMB    = ISNULL(SUM(CAST(IntegerData AS BIGINT) * 8.0 / 1024.0), 0)
       FROM sys.fn_trace_gettable(@TracePath, DEFAULT)
       WHERE EventClass IN (92, 93)
         AND DatabaseName = N''tempdb''
         AND StartTime >= DATEADD(MINUTE, -@WindowMinutes, GETDATE());
   END

   -- 4. Determine whether any trigger rule fired (respecting cooldown)
   DECLARE @LastAlertTime DATETIME2(3) = (
       SELECT MAX(SampleTime) FROM msdb.dbo.DBA_TempDB_GrowthHistory WHERE AlertSent = 1
   );
   DECLARE @InCooldown BIT = CASE
       WHEN @LastAlertTime IS NOT NULL AND @LastAlertTime > DATEADD(MINUTE, -@CooldownMinutes, @Now) THEN 1
       ELSE 0
   END;

   DECLARE @TriggerReason NVARCHAR(500) = N'''';
   IF @GrowthMB >= @RapidGrowthMB
       SET @TriggerReason += CONCAT(N''Rapid Size Jump (+'', @GrowthMB, N'' MB in '', @WindowMinutes, N''m); '');
   IF @GrowthPct >= @RapidGrowthPct
       SET @TriggerReason += CONCAT(N''Rapid % Growth (+'', @GrowthPct, N''%); '');
   IF @AutoGrowCount >= @AutoGrowBurstCount
       SET @TriggerReason += CONCAT(@AutoGrowCount, N'' Auto-Grow Events (+'', @AutoGrowMB, N'' MB); '');
   IF @UsedPct >= @EarlyWarnUsedPct
       SET @TriggerReason += CONCAT(N''High Internal Usage ('', @UsedPct, N''% used); '');

   DECLARE @ShouldAlert BIT = CASE WHEN LEN(@TriggerReason) > 0 AND @InCooldown = 0 THEN 1 ELSE 0 END;

   INSERT INTO msdb.dbo.DBA_TempDB_GrowthHistory (SampleTime, AllocatedSizeMB, InternalUsedMB, ConfiguredMaxMB, AlertSent)
   VALUES (@Now, @CurrentAllocatedMB, @InternalUsedMB, @ConfiguredMaxMB, @ShouldAlert);

   -- Prune history older than 7 days
   DELETE FROM msdb.dbo.DBA_TempDB_GrowthHistory WHERE SampleTime < DATEADD(DAY, -7, @Now);

   IF @ShouldAlert = 1
   BEGIN
       -- Capture Top 5 active TempDB consumers (Session + Task allocations)
       IF OBJECT_ID(N''tempdb..#TopConsumers'') IS NOT NULL DROP TABLE #TopConsumers;

       ;WITH SessionSpace AS (
           SELECT
               ssu.session_id,
               CAST((ssu.user_objects_alloc_page_count - ssu.user_objects_dealloc_page_count
                   + ssu.internal_objects_alloc_page_count - ssu.internal_objects_dealloc_page_count) * 8.0 / 1024.0 AS DECIMAL(12,2)) AS SessionNetMB,
               CAST(ISNULL(tsu.TaskAllocPages, 0) * 8.0 / 1024.0 AS DECIMAL(12,2)) AS ActiveTaskMB
           FROM tempdb.sys.dm_db_session_space_usage ssu
           OUTER APPLY (
               SELECT SUM(CAST(user_objects_alloc_page_count - user_objects_dealloc_page_count
                             + internal_objects_alloc_page_count - internal_objects_dealloc_page_count AS BIGINT)) AS TaskAllocPages
               FROM tempdb.sys.dm_db_task_space_usage t
               WHERE t.session_id = ssu.session_id
           ) tsu
           WHERE ssu.session_id > 50
       )
       SELECT TOP (5)
           sp.session_id AS SPID,
           ISNULL(es.login_name, N''-'') AS EffectiveLogin,
           ISNULL(es.original_login_name, N''-'') AS OriginalLogin,
           ISNULL(es.host_name, N''-'') AS HostName,
           ISNULL(es.program_name, N''-'') AS ApplicationName,
           CAST(CASE WHEN sp.SessionNetMB + sp.ActiveTaskMB < 0 THEN 0
                     ELSE sp.SessionNetMB + sp.ActiveTaskMB END AS DECIMAL(12,2)) AS TempDBUsedMB,
           ISNULL(LEFT(st.text, 250), N''(Idle / Cached Temp Object)'') AS QuerySnippet
       INTO #TopConsumers
       FROM SessionSpace sp
       JOIN sys.dm_exec_sessions es ON sp.session_id = es.session_id
       LEFT JOIN sys.dm_exec_requests er ON sp.session_id = er.session_id
       OUTER APPLY sys.dm_exec_sql_text(er.sql_handle) st
       WHERE sp.SessionNetMB + sp.ActiveTaskMB > 0
       ORDER BY TempDBUsedMB DESC;

       DECLARE @ConsumerRows NVARCHAR(MAX) = CAST((
           SELECT
               td = CAST(SPID AS NVARCHAR(10)),          N'''',
               td = EffectiveLogin,                       N'''',
               td = OriginalLogin,                        N'''',
               td = HostName,                             N'''',
               td = ApplicationName,                      N'''',
               td = CAST(TempDBUsedMB AS NVARCHAR(20)),   N'''',
               td = QuerySnippet
           FROM #TopConsumers
           ORDER BY TempDBUsedMB DESC
           FOR XML PATH(''tr''), TYPE
       ) AS NVARCHAR(MAX));

       DECLARE @Subject NVARCHAR(255) = N''[WARNING] Rapid TempDB Growth / Pressure on '' + @@SERVERNAME;
       DECLARE @HtmlBody NVARCHAR(MAX) = N''
       <html>
       <head>
           <style>
               body { font-family: Segoe UI, Arial, sans-serif; color: #1f2937; background-color: #f3f4f6; margin: 0; padding: 20px; }
               .card { background: #ffffff; border: 1px solid #d1d5db; border-radius: 8px; padding: 20px; max-width: 1100px; }
               h2 { color: #c2410c; margin-top: 0; }
               h3 { color: #374151; margin-top: 20px; margin-bottom: 8px; }
               table { border-collapse: collapse; width: 100%; font-size: 13px; margin-top: 8px; }
               th { background-color: #9a3412; color: #ffffff; text-align: left; padding: 9px 12px; border: 1px solid #7c2d12; }
               td { padding: 8px 12px; border: 1px solid #e5e7eb; vertical-align: top; }
               tr:nth-child(even) td { background-color: #fff7ed; }
               .badge { display: inline-block; padding: 4px 8px; background: #ffedd5; color: #9a3412; border-radius: 4px; font-weight: 600; font-size: 12px; }
           </style>
       </head>
       <body>
           <div class="card">
               <h2>Rapid TempDB Growth / Early Pressure Alert</h2>
               <p><strong>Server:</strong> '' + @@SERVERNAME + N'' &nbsp;|&nbsp; <strong>Detected At:</strong> '' + CONVERT(NVARCHAR(23), @Now, 121) + N''</p>
               <p><span class="badge">Trigger: '' + @TriggerReason + N''</span></p>
               <h3>TempDB Space Summary</h3>
               <table>
                   <thead>
                       <tr>
                           <th>Baseline (5m Ago)</th>
                           <th>Current Allocated</th>
                           <th>Growth Delta</th>
                           <th>Internal Used (%)</th>
                           <th>User / Internal / VerStore MB</th>
                           <th>Configured MaxSize</th>
                           <th>5m AutoGrows</th>
                       </tr>
                   </thead>
                   <tbody>
                       <tr>
                           <td>'' + CAST(@BaselineSizeMB AS NVARCHAR(20)) + N'' MB</td>
                           <td>'' + CAST(@CurrentAllocatedMB AS NVARCHAR(20)) + N'' MB</td>
                           <td>+'' + CAST(@GrowthMB AS NVARCHAR(20)) + N'' MB ('' + CAST(@GrowthPct AS NVARCHAR(20)) + N''%)</td>
                           <td>'' + CAST(@InternalUsedMB AS NVARCHAR(20)) + N'' MB ('' + CAST(@UsedPct AS NVARCHAR(20)) + N''%)</td>
                           <td>'' + CAST(@UserObjMB AS NVARCHAR(20)) + N'' / '' + CAST(@InternalObjMB AS NVARCHAR(20)) + N'' / '' + CAST(@VersionStoreMB AS NVARCHAR(20)) + N''</td>
                           <td>'' + ISNULL(CAST(@ConfiguredMaxMB AS NVARCHAR(20)) + N'' MB'', N''Unlimited'') + N''</td>
                           <td>'' + CAST(@AutoGrowCount AS NVARCHAR(10)) + N'' (+'' + CAST(@AutoGrowMB AS NVARCHAR(20)) + N'' MB)</td>
                       </tr>
                   </tbody>
               </table>
               <h3>Top Active TempDB Space Consumers</h3>
               <table>
                   <thead>
                       <tr>
                           <th>SPID</th>
                           <th>Effective Login</th>
                           <th>Original Login</th>
                           <th>Host</th>
                           <th>Application</th>
                           <th>TempDB Used (MB)</th>
                           <th>Running Query</th>
                       </tr>
                   </thead>
                   <tbody>'' + ISNULL(@ConsumerRows, N''<tr><td colspan="7">No active user session allocations remaining (likely completed or version store).</td></tr>'') + N''</tbody>
               </table>
           </div>
       </body>
       </html>'';

       EXEC msdb.dbo.sp_send_dbmail
           @profile_name = N''Papercut_Local_Profile'',
           @recipients   = N''dba@anywhere.example'',
           @subject      = @Subject,
           @body         = @HtmlBody,
           @body_format  = N''HTML'',
           @importance   = N''HIGH'';
   END
   ';
   GO

   -- Attach a 1-minute schedule so the job proactively monitors TempDB in the background
   IF NOT EXISTS (SELECT 1 FROM msdb.dbo.sysschedules WHERE name = N'Every_1_Minute_TempDB_Watch')
   BEGIN
       EXEC dbo.sp_add_schedule
           @schedule_name        = N'Every_1_Minute_TempDB_Watch',
           @enabled              = 1,
           @freq_type            = 4, -- Daily
           @freq_interval        = 1,
           @freq_subday_type     = 4, -- Minutes
           @freq_subday_interval = 1;
   END

   EXEC dbo.sp_attach_schedule
       @job_name      = N'Alert_TempDB_RapidGrowth',
       @schedule_name = N'Every_1_Minute_TempDB_Watch';

   EXEC dbo.sp_add_jobserver
       @job_name    = N'Alert_TempDB_RapidGrowth',
       @server_name = N'(local)';
   GO
   ```

#### Testing `Alert_TempDB_RapidGrowth` Safely
1. **Run once to establish the baseline snapshot:**
   ```sql
   EXEC msdb.dbo.sp_start_job @job_name = N'Alert_TempDB_RapidGrowth';
   GO
   ```
2. **Simulate rapid `#temp` table growth (~160 MB) and trigger the alert:**
   ```sql
   CREATE TABLE #RapidGrowthTest (
       ID INT IDENTITY(1,1) PRIMARY KEY,
       Padding CHAR(4000) NOT NULL DEFAULT REPLICATE('X', 4000)
   );

   -- Insert ~40,000 rows (~160 MB) into TempDB
   INSERT INTO #RapidGrowthTest (Padding)
   SELECT TOP (40000) REPLICATE('X', 4000)
   FROM sys.all_objects a
   CROSS JOIN sys.all_objects b;
   GO

   -- Run the job immediately (while #RapidGrowthTest is still open so Top Consumers shows this SPID!)
   EXEC msdb.dbo.sp_start_job @job_name = N'Alert_TempDB_RapidGrowth';
   GO

   -- Wait 5 seconds, check Papercut SMTP, then clean up
   WAITFOR DELAY '00:00:05';
   DROP TABLE #RapidGrowthTest;
   GO
   ```

---

### Step 11.4 — Send HTML/CSS Mail If `TempDB` Files Shrink in Size (`Alert_TempDB_Shrink`) + Test
**Task:** *Send mail if TempDB files shrink in size. Test the solution.*

#### Why Compare Persistent File Sizes (Plus Default Trace)?
Default Trace's `EventClass IN (94, 95)` only logs **automatic** `AUTO_SHRINK` events—it does **not** fire when a DBA runs `DBCC SHRINKFILE`, uses the SSMS Shrink GUI, or restarts SQL Server (which resets `tempdb` back to initial size).
By tracking every `tempdb` file's last observed `size` in **`msdb.dbo.DBA_TempDB_FileBaseline`**, we catch **100% of shrink events** regardless of cause, and enrich the alert with **Default Trace `EventClass = 116` (`Audit DBCC Event`)** to show *who* ran `DBCC SHRINKFILE` / `DBCC SHRINKDATABASE`!

#### How to do it
1. **Create the file-size baseline table in `msdb`:**
   ```sql
   USE [msdb];
   GO

   IF OBJECT_ID(N'dbo.DBA_TempDB_FileBaseline', N'U') IS NULL
   BEGIN
       CREATE TABLE dbo.DBA_TempDB_FileBaseline (
           FileID        INT            NOT NULL PRIMARY KEY,
           LogicalName   SYSNAME        NOT NULL,
           FileType      NVARCHAR(60)   NOT NULL,
           PhysicalName  NVARCHAR(260)  NOT NULL,
           LastSizeMB    DECIMAL(12, 2) NOT NULL,
           LastCheckedAt DATETIME2(3)   NOT NULL DEFAULT SYSDATETIME()
       );
   END
   GO
   ```

2. **Create the SQL Agent Job `Alert_TempDB_Shrink`:**
   ```sql
   USE [msdb];
   GO

   IF EXISTS (SELECT 1 FROM msdb.dbo.sysjobs WHERE name = N'Alert_TempDB_Shrink')
       EXEC msdb.dbo.sp_delete_job @job_name = N'Alert_TempDB_Shrink', @delete_unused_schedule = 1;
   GO

   EXEC dbo.sp_add_job
       @job_name    = N'Alert_TempDB_Shrink',
       @enabled     = 1,
       @description = N'Detects any reduction in TempDB data or log file size (DBCC SHRINKFILE, AUTO_SHRINK, or restart reset) and sends an HTML/CSS alert.';
   GO

   EXEC dbo.sp_add_jobstep
       @job_name      = N'Alert_TempDB_Shrink',
       @step_name     = N'Compare TempDB File Sizes and Notify on Shrink',
       @subsystem     = N'TSQL',
       @database_name = N'msdb',
       @command       = N'
   SET NOCOUNT ON;
   SET QUOTED_IDENTIFIER ON;

   DECLARE @Now            DATETIME2(3) = SYSDATETIME();
   DECLARE @SqlStartTime   DATETIME2(3) = (SELECT sqlserver_start_time FROM sys.dm_os_sys_info);
   DECLARE @TracePath      NVARCHAR(260) = (SELECT [path] FROM sys.traces WHERE is_default = 1);

   -- 1. Seed baseline on very first run
   INSERT INTO msdb.dbo.DBA_TempDB_FileBaseline (FileID, LogicalName, FileType, PhysicalName, LastSizeMB, LastCheckedAt)
   SELECT
       df.file_id,
       df.name,
       df.type_desc,
       df.physical_name,
       CAST(df.size * 8.0 / 1024.0 AS DECIMAL(12,2)),
       @Now
   FROM tempdb.sys.database_files df
   WHERE NOT EXISTS (
       SELECT 1 FROM msdb.dbo.DBA_TempDB_FileBaseline b WHERE b.FileID = df.file_id
   );

   -- 2. Detect any TempDB file whose current size is strictly smaller than baseline
   IF OBJECT_ID(N''tempdb..#ShrunkFiles'') IS NOT NULL DROP TABLE #ShrunkFiles;

   SELECT
       df.file_id                                                       AS FileID,
       df.name                                                          AS LogicalName,
       df.type_desc                                                     AS FileType,
       df.physical_name                                                 AS PhysicalName,
       b.LastSizeMB                                                     AS PreviousSizeMB,
       CAST(df.size * 8.0 / 1024.0 AS DECIMAL(12,2))                    AS CurrentSizeMB,
       b.LastSizeMB - CAST(df.size * 8.0 / 1024.0 AS DECIMAL(12,2))     AS ShrunkByMB,
       b.LastCheckedAt                                                  AS BaselineTime
   INTO #ShrunkFiles
   FROM tempdb.sys.database_files df
   JOIN msdb.dbo.DBA_TempDB_FileBaseline b ON df.file_id = b.FileID
   WHERE CAST(df.size * 8.0 / 1024.0 AS DECIMAL(12,2)) < b.LastSizeMB;

   -- 3. If shrink detected, look up DBCC / Auto-Shrink attribution in Default Trace and email DBA
   IF EXISTS (SELECT 1 FROM #ShrunkFiles)
   BEGIN
       DECLARE @MinBaseline DATETIME2(3) = (SELECT MIN(BaselineTime) FROM #ShrunkFiles);
       DECLARE @TraceContext NVARCHAR(MAX) = N'''';

       IF @TracePath IS NOT NULL
       BEGIN
           SELECT @TraceContext = CAST((
               SELECT
                   td = CONVERT(NVARCHAR(23), StartTime, 121),                  N'''',
                   td = CASE EventClass
                            WHEN 94  THEN N''AUTO_SHRINK (Data)''
                            WHEN 95  THEN N''AUTO_SHRINK (Log)''
                            WHEN 116 THEN N''DBCC Command''
                        END,                                                    N'''',
                   td = ISNULL(LoginName, N''-''),                              N'''',
                   td = ISNULL(SessionLoginName, N''-''),                       N'''',
                   td = ISNULL(HostName, N''-''),                               N'''',
                   td = ISNULL(ApplicationName, N''-''),                        N'''',
                   td = ISNULL(CAST(TextData AS NVARCHAR(400)), N''-'')
               FROM sys.fn_trace_gettable(@TracePath, DEFAULT)
               WHERE StartTime >= DATEADD(SECOND, -5, @MinBaseline)
                 AND (
                       (EventClass IN (94, 95) AND DatabaseName = N''tempdb'')
                    OR (EventClass = 116 AND CAST(TextData AS NVARCHAR(MAX)) LIKE N''%SHRINK%'')
                 )
               ORDER BY StartTime DESC
               FOR XML PATH(''tr''), TYPE
           ) AS NVARCHAR(MAX));
       END

       DECLARE @RestartNote NVARCHAR(300) = CASE
           WHEN @SqlStartTime > @MinBaseline
           THEN N''Note: SQL Server restarted at '' + CONVERT(NVARCHAR(23), @SqlStartTime, 121) + N'' (TempDB resets to initial size on restart).''
           ELSE N''No instance restart occurred since last check (likely manual DBCC SHRINKFILE / SHRINKDATABASE or AUTO_SHRINK).''
       END;

       DECLARE @FileRows NVARCHAR(MAX) = CAST((
           SELECT
               td = LogicalName,                                N'''',
               td = FileType,                                   N'''',
               td = CAST(PreviousSizeMB AS NVARCHAR(20)) + N'' MB'', N'''',
               td = CAST(CurrentSizeMB AS NVARCHAR(20))  + N'' MB'', N'''',
               td = N''-'' + CAST(ShrunkByMB AS NVARCHAR(20)) + N'' MB'', N'''',
               td = PhysicalName
           FROM #ShrunkFiles
           ORDER BY FileID
           FOR XML PATH(''tr''), TYPE
       ) AS NVARCHAR(MAX));

       DECLARE @Subject NVARCHAR(255) = N''[AUDIT] TempDB File Shrink Detected on '' + @@SERVERNAME;
       DECLARE @HtmlBody NVARCHAR(MAX) = N''
       <html>
       <head>
           <style>
               body { font-family: Segoe UI, Arial, sans-serif; color: #1f2937; background-color: #f3f4f6; margin: 0; padding: 20px; }
               .card { background: #ffffff; border: 1px solid #d1d5db; border-radius: 8px; padding: 20px; max-width: 1100px; }
               h2 { color: #6d28d9; margin-top: 0; }
               h3 { color: #374151; margin-top: 18px; margin-bottom: 8px; }
               .meta { font-size: 13px; color: #4b5563; margin-bottom: 12px; }
               table { border-collapse: collapse; width: 100%; font-size: 13px; margin-top: 6px; }
               th { background-color: #5b21b6; color: #ffffff; text-align: left; padding: 9px 12px; border: 1px solid #4c1d95; }
               td { padding: 8px 12px; border: 1px solid #e5e7eb; vertical-align: top; }
               tr:nth-child(even) td { background-color: #f5f3ff; }
           </style>
       </head>
       <body>
           <div class="card">
               <h2>TempDB File Shrink Alert</h2>
               <div class="meta">
                   <strong>Server:</strong> '' + @@SERVERNAME + N'' &nbsp;|&nbsp;
                   <strong>Detected At:</strong> '' + CONVERT(NVARCHAR(23), @Now, 121) + N''<br/>
                   '' + @RestartNote + N''
               </div>
               <h3>Shrunk TempDB Files</h3>
               <table>
                   <thead>
                       <tr>
                           <th>Logical File</th>
                           <th>Type</th>
                           <th>Previous Size</th>
                           <th>Current Size</th>
                           <th>Shrunk By</th>
                           <th>Physical Path</th>
                       </tr>
                   </thead>
                   <tbody>'' + ISNULL(@FileRows, N'''') + N''</tbody>
               </table>'' +
               CASE WHEN @TraceContext IS NOT NULL AND LEN(@TraceContext) > 0 THEN N''
               <h3>Default Trace Shrink / DBCC Attribution</h3>
               <table>
                   <thead>
                       <tr>
                           <th>Timestamp</th>
                           <th>Event</th>
                           <th>Effective Login</th>
                           <th>Original Login</th>
                           <th>Host</th>
                           <th>Application</th>
                           <th>Command</th>
                       </tr>
                   </thead>
                   <tbody>'' + @TraceContext + N''</tbody>
               </table>'' ELSE N'''' END + N''
           </div>
       </body>
       </html>'';

       EXEC msdb.dbo.sp_send_dbmail
           @profile_name = N''Papercut_Local_Profile'',
           @recipients   = N''dba@anywhere.example'',
           @subject      = @Subject,
           @body         = @HtmlBody,
           @body_format  = N''HTML'';
   END

   -- 4. Update baseline to current sizes for all existing TempDB files
   UPDATE b
   SET b.LogicalName   = df.name,
       b.FileType      = df.type_desc,
       b.PhysicalName  = df.physical_name,
       b.LastSizeMB    = CAST(df.size * 8.0 / 1024.0 AS DECIMAL(12,2)),
       b.LastCheckedAt = @Now
   FROM msdb.dbo.DBA_TempDB_FileBaseline b
   JOIN tempdb.sys.database_files df ON b.FileID = df.file_id;
   ';
   GO

   EXEC dbo.sp_attach_schedule
       @job_name      = N'Alert_TempDB_Shrink',
       @schedule_name = N'Every_1_Minute_TempDB_Watch';

   EXEC dbo.sp_add_jobserver
       @job_name    = N'Alert_TempDB_Shrink',
       @server_name = N'(local)';
   GO
   ```

#### Testing `Alert_TempDB_Shrink`
1. **Run once to record the current baseline size** (e.g., `8 MB` or `64 MB`):
   ```sql
   EXEC msdb.dbo.sp_start_job @job_name = N'Alert_TempDB_Shrink';
   WAITFOR DELAY '00:00:03';
   SELECT * FROM msdb.dbo.DBA_TempDB_FileBaseline;
   GO
   ```
2. **Grow `tempdev` to `128 MB` and update the baseline** (simulating normal workload growth):
   ```sql
   ALTER DATABASE [tempdb] MODIFY FILE (NAME = N'tempdev', SIZE = 128MB);
   GO
   EXEC msdb.dbo.sp_start_job @job_name = N'Alert_TempDB_Shrink';
   WAITFOR DELAY '00:00:03';
   SELECT * FROM msdb.dbo.DBA_TempDB_FileBaseline WHERE LogicalName = N'tempdev';
   GO
   ```
3. **Shrink `tempdev` down to `32 MB` via `DBCC SHRINKFILE` and run `Alert_TempDB_Shrink`:**
   ```sql
   USE [tempdb];
   GO
   DBCC SHRINKFILE (N'tempdev', 32);
   GO
   EXEC msdb.dbo.sp_start_job @job_name = N'Alert_TempDB_Shrink';
   GO
   ```
4. Check **Papercut SMTP**: you will receive `[AUDIT] TempDB File Shrink Detected` displaying `tempdev` shrinking from `128.00 MB` $\rightarrow$ `32.00 MB` (`-96.00 MB`) **plus** the Default Trace row identifying your login, host, SSMS, and `DBCC SHRINKFILE (N'tempdev', 32)`!

---

## Part 12: `AdventureWorks2022` Space Monitoring & `sys.sp_spaceused`

### Step 12.1 — Conditionally Restore `AdventureWorks2022` If It Doesn't Exist
**Task:** *Restore database `AdventureWorks2022` if it doesn't exist. (This is not the light version... `LT2022`.)*

#### How to do it
Uses `C:\Exo\Database\AdventureWorks2022.bak` (from Part 1) and checks `DB_ID(N'AdventureWorks2022')` first so the script is completely safe and idempotent:

```sql
USE [master];
GO

IF DB_ID(N'AdventureWorks2022') IS NULL
BEGIN
    PRINT N'AdventureWorks2022 not found. Restoring from C:\Exo\Database\AdventureWorks2022.bak...';

    RESTORE DATABASE [AdventureWorks2022]
    FROM DISK = N'C:\Exo\Database\AdventureWorks2022.bak'
    WITH MOVE N'AdventureWorks2022'     TO N'C:\Exo\Database\AdventureWorks2022.mdf',
         MOVE N'AdventureWorks2022_log' TO N'C:\Exo\Database\AdventureWorks2022_log.ldf',
         RECOVERY, STATS = 10;
END
ELSE
BEGIN
    PRINT N'Database [AdventureWorks2022] already exists (state: ' +
          CAST(DATABASEPROPERTYEX(N'AdventureWorks2022', 'Status') AS NVARCHAR(50)) + N'). Skipping restore.';
END
GO
```

*(If `C:\Exo\Database\AdventureWorks2022.bak` was deleted, re-download it first: `https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak`.)*

---

### Step 12.2 — Query Used Space and Free Space (2 Rows: Data vs. Transaction Log)
**Task:**
1. *Create a query that lists database used space and free space in `AdventureWorks2022`.*
2. *Adjust your query so output is two rows: one for data files and one for the transaction log file.*
3. *Why is it important to monitor used and free space in a production database?*

#### How to do it
**Step A — Per-File Breakdown (`sys.database_files` + `FILEPROPERTY`):**
```sql
USE [AdventureWorks2022];
GO

SELECT
    df.file_id,
    df.name AS LogicalName,
    df.type_desc AS FileType,
    CAST(df.size * 8.0 / 1024.0 AS DECIMAL(12, 2)) AS AllocatedSpaceMB,
    CAST(FILEPROPERTY(df.name, 'SpaceUsed') * 8.0 / 1024.0 AS DECIMAL(12, 2)) AS UsedSpaceMB,
    CAST((df.size - FILEPROPERTY(df.name, 'SpaceUsed')) * 8.0 / 1024.0 AS DECIMAL(12, 2)) AS FreeSpaceMB,
    CAST(FILEPROPERTY(df.name, 'SpaceUsed') * 100.0 / NULLIF(df.size, 0) AS DECIMAL(5, 2)) AS UsedPct
FROM sys.database_files df
ORDER BY df.file_id;
GO
```

**Step B — Adjusted Query Returning Exactly Two Rows (One for Data Files, One for Transaction Log File):**
```sql
USE [AdventureWorks2022];
GO

SELECT
    CASE df.[type]
        WHEN 0 THEN N'Data Files'
        WHEN 1 THEN N'Transaction Log'
        ELSE df.type_desc
    END AS FileCategory,
    COUNT(*) AS FileCount,
    CAST(SUM(CAST(df.size AS BIGINT)) * 8.0 / 1024.0 AS DECIMAL(12, 2)) AS TotalAllocatedMB,
    CAST(SUM(CAST(FILEPROPERTY(df.name, 'SpaceUsed') AS BIGINT)) * 8.0 / 1024.0 AS DECIMAL(12, 2)) AS UsedSpaceMB,
    CAST(SUM(CAST(df.size - FILEPROPERTY(df.name, 'SpaceUsed') AS BIGINT)) * 8.0 / 1024.0 AS DECIMAL(12, 2)) AS FreeSpaceMB,
    CAST(
        SUM(CAST(FILEPROPERTY(df.name, 'SpaceUsed') AS BIGINT)) * 100.0
        / NULLIF(SUM(CAST(df.size AS BIGINT)), 0)
        AS DECIMAL(5, 2)
    ) AS UsedPct,
    CAST(
        SUM(CAST(df.size - FILEPROPERTY(df.name, 'SpaceUsed') AS BIGINT)) * 100.0
        / NULLIF(SUM(CAST(df.size AS BIGINT)), 0)
        AS DECIMAL(5, 2)
    ) AS FreePct
FROM sys.database_files df
WHERE df.[type] IN (0, 1)
GROUP BY
    CASE df.[type]
        WHEN 0 THEN N'Data Files'
        WHEN 1 THEN N'Transaction Log'
        ELSE df.type_desc
    END
ORDER BY FileCategory ASC; -- 'Data Files' row 1, 'Transaction Log' row 2
GO
```

#### Key Learning & Intentional Trap
- **Trap (`FILEPROPERTY` Database Context):** `FILEPROPERTY(name, 'SpaceUsed')` always evaluates against the **current `USE [...]` database context**—never the database prefix on `sys.database_files`! If your query window is in `master` and you select from `AdventureWorks2022.sys.database_files`, `FILEPROPERTY` looks up `AdventureWorks2022`'s logical filename inside `master` and returns **`NULL`**. Always execute `USE [AdventureWorks2022];` first (or use dynamic SQL / `sp_executesql` inside `AdventureWorks2022`).

#### Why Is It Important to Monitor Used and Free Space in a Production Database?
1. **Prevent Sudden Out-of-Space Outages (`Error 1105` / `Error 9002`):** If data or log files hit disk capacity or `MAXSIZE` with 0% free space, inserts, updates, and deletes fail immediately and the application goes down.
2. **Avoid Autogrowth Stalls & VLF Fragmentation:** Frequent unplanned autogrowth pauses transactions while the OS allocates and zero-initializes space (especially for `.ldf` log files, which cannot use Instant File Initialization and accumulate excessive **VLFs** that slow down backups and crash recovery).
3. **Catch Runaway Transaction Logs Early:** Rising `UsedSpaceMB` inside the transaction log warns you immediately of a failed log backup job, a forgotten open transaction (`DBCC OPENTRAN`), or replication/AlwaysOn `log_reuse_wait_desc` delays.
4. **Capacity Planning & Maintenance Window Sizing:** Tracking free space ensures enough headroom exists for online index rebuilds, `DBCC CHECKDB`, and predictable SAN/disk expansion before emergencies.

---

### Step 12.3 — Run `EXECUTE AdventureWorks2022.sys.sp_spaceused;` & Compare the Two Methods
**Task:**
1. *Run `EXECUTE AdventureWorks2022.sys.sp_spaceused;`*
2. *Explain if there are any differences between the two methods.*

#### How to do it
```sql
EXECUTE AdventureWorks2022.sys.sp_spaceused;
GO
```
*(Optional: pass `@updateusage = N'TRUE'` if you want SQL Server to run `DBCC UPDATEUSAGE` first to refresh any out-of-sync page counts.)*

#### Differences Between `sys.database_files` + `FILEPROPERTY` vs. `sys.sp_spaceused`

| Comparison Aspect | `sys.database_files` + `FILEPROPERTY(..., 'SpaceUsed')` (2-Row Query) | `EXECUTE AdventureWorks2022.sys.sp_spaceused` |
| :--- | :--- | :--- |
| **Data vs. Transaction Log Separation** | **Explicitly separates Data files (Row 1) and Transaction Log file (Row 2)**—showing exact used vs. free MB for *both* `.mdf`/`.ndf` and `.ldf`. | **Does NOT separate or report transaction log free/used space!** Result Set 1 combines Data + Log allocated size into `database_size`, while `unallocated space` and Result Set 2 measure **Data files only**. |
| **Output Structure & Automation** | Returns **1 relational result set** with numeric `DECIMAL` MB and `%` columns—ready for `INSERT INTO` monitoring tables, alerts, and dashboards. | Returns **2 separate result sets** with formatted string units (e.g., `'208.00 MB'`, `'194368 KB'`), making programmatic alerting or `INSERT ... EXEC` awkward. |
| **Object-Level Breakdown** | Shows file-level allocated vs. space used by extents—does **not** split data pages vs. index pages vs. reserved-but-unused pages. | Result Set 2 breaks data-file usage down into **`reserved`**, **`data`**, **`index_size`**, and **`unused`** (pages reserved inside extents for tables/indexes that don't yet hold rows). |
| **How "Free Space" Is Calculated** | `size - FILEPROPERTY(name, 'SpaceUsed')` = **unallocated extent space** inside each file (data and log separately). | `unallocated space` = unallocated extent space in **data files only** (excluding `unused` pages already reserved inside object extents, and excluding log space). |
| **Context & Freshness** | Requires `USE [AdventureWorks2022]` context because of `FILEPROPERTY`; reads live file allocation bitmaps directly. | Can be called remotely from any database (`EXECUTE AdventureWorks2022.sys.sp_spaceused;`); Result Set 2 relies on `sys.allocation_units`/`sys.partitions` metadata (occasionally needs `@updateusage = N'TRUE'` after heavy DDL). |

---

## Part 13: Live Troubleshooting Challenge — `sqlchallenges.de` (`dbo.orders` 0 Records & Missing `ERP_Demo`)

**Context (from Michael's emails — Nov 26 & Dec 1, 2026):**
> *"Simon gjorde mig opmærksom på, at tabellen `dbo.orders` ikke indeholder data. Ordre data bliver automatisk kopieret fra `ERP_Demo` database. Eller det er i hvert fald intentionen fra udvikleren (Uwe Ricken). Jeg/vi er ikke system administratorer i `sqlchallenges` setup'et. Så jeg har ikke adgang til `ERP_Demo` databasen. Du er meget velkommen til at give det et skud (troubleshooting)."*
>
> - **Thursday, Nov 26:** `dbo.orders` had **0 records**, while `dbo.customers` was created and populated as expected, and `ERP_Demo` was visible on the server.
> - **Tuesday, Dec 1:** `ERP_Demo` is no longer present at all, and running `create_challenge` creates **neither `dbo.orders` nor `dbo.customers`** — with no online references to the error.

> [!IMPORTANT]
> **Executive Summary (Root Cause Found Live on `2026-12-02`):**
> Even **without `sysadmin` privileges**, read-only DMVs (`VIEW SERVER STATE`) and `msdb` restore history prove the exact root cause is **disk space exhaustion on volume `C:\` of Uwe Ricken's Azure SQL Server VM**:
> - `ERP_Demo` requires **`20.25 GB`** on `C:\` (`20.00 GB` `.mdf` + `0.25 GB` `.ldf`).
> - Even **without** `ERP_Demo` on disk, `C:\` (`125.73 GB` total) currently has only **`19.65 GB` free** (`19.65 GB < 20.25 GB`).
> - On **Thursday, Nov 26**, `ERP_Demo` was still present from Sunday Nov 22's weekly restore, leaving `C:\` nearly full—just enough room for `dbo.customers` (`1,607,957` rows, ~`219 MB`), before `dbo.orders` (~`2.2M` rows, ~`296 MB` + log growth) failed out-of-space and was silently swallowed by `create_challenge`'s `TRY...CATCH` block.
> - On **Sunday, Nov 29 at `00:00:01`**, the weekly Sunday restore job dropped `ERP_Demo` and failed to restore it (`19.65 GB` free < `20.25 GB` required → **Error 3257**), leaving `ERP_Demo` completely missing by **Tuesday, Dec 1**!

---

### Step 13.1 — Connect, Verify Non-`sysadmin` Permissions & Reproduce the Failure
**Connection Details (published on [sqlchallenges.de](https://www.sqlchallenges.de/)):**
- **Server:** `sqlchallenges.germanywestcentral.cloudapp.azure.com,1433`
- **Authentication:** SQL Server Authentication (`sqlchallenge` / `sqlchallenge#2025!`)
- **Encryption:** Mandatory, Trust Server Certificate = `True`

> [!WARNING]
> **Make sure your SSMS query window is connected to `sqlchallenges.germanywestcentral.cloudapp.azure.com,1433`** — **NOT** your local `.\EXO` instance! Running Step 13.1 / 13.2 against `.\EXO` fails with `Msg 911: Database 'sqlchallenge' does not exist`. Verify `SELECT @@SERVERNAME;` returns **`sqlchallenges`** before running the queries below.

#### 1. Inspect What a Non-`sysadmin` Login *Can* Legitimately See
You don't need `sysadmin` to troubleshoot a SQL Server! Checking `fn_my_permissions(NULL, 'SERVER')` shows the `sqlchallenge` login is explicitly granted **`VIEW SERVER STATE`**, **`VIEW SERVER PERFORMANCE STATE`**, **`VIEW SERVER SECURITY STATE`**, **`VIEW ANY DATABASE`**, **`CREATE ANY EVENT SESSION`**, plus read access to `msdb` backup/restore history tables:

```sql
SELECT @@SERVERNAME AS ServerName, @@VERSION AS SqlVersion, SUSER_SNAME() AS CurrentLogin;

-- Check server-level permissions granted to sqlchallenge
SELECT permission_name
FROM sys.fn_my_permissions(NULL, 'SERVER')
ORDER BY permission_name;

-- Check all visible databases on the instance
SELECT name, database_id, state_desc, create_date
FROM sys.databases
ORDER BY database_id;
GO
```

**Observed Output (`2026-12-02`):**
| `database_id` | `name` | `state_desc` | `create_date` |
| :---: | :--- | :--- | :--- |
| `1` | `master` | `ONLINE` | `2003-04-08 09:13:36` |
| `2` | `tempdb` | `ONLINE` | `2026-10-23 03:19:48` |
| `3` | `model` | `ONLINE` | `2003-04-08 09:13:36` |
| `4` | `msdb` | `ONLINE` | `2022-10-08 06:31:57` |
| `5` | `sqlchallenge` | `ONLINE` | `2025-01-12 09:27:19` |
| `8` | `voucher` | `ONLINE` | `2025-06-18 04:40:27` |

*(Notice `ERP_Demo` is completely absent — `DB_ID(N'ERP_Demo')` returns `NULL` — and `database_id = 7` is missing!)*

#### 2. Reproduce Michael's Exact Command
```sql
EXEC [sqlchallenge].[dbo].[create_challenge]
    @challenge_name = N'SQL Challenge #1 – When the marketing department calls';
GO
```

**Observed Output:**
```text
CREATE DATABASE [8AD39BA3-17D9-49C3-8DFD-153980A26CE4];
ALTER AUTHORIZATION ON DATABASE:: [8AD39BA3-17D9-49C3-8DFD-153980A26CE4] TO [db_owner];
USE [8AD39BA3-17D9-49C3-8DFD-153980A26CE4];
        IF USER_ID(N'sqlchallenge') IS NULL
            CREATE USER sqlchallenge FROM LOGIN sqlchallenge;
USE [8AD39BA3-17D9-49C3-8DFD-153980A26CE4];ALTER ROLE [db_owner] ADD MEMBER [sqlchallenge];
Dropping existing table [dbo].[customers] if it exists.
Dropping table [dbo].[orders] if it exists
preparing table [dbo].[customers] and fill it with data.
SELECT * INTO [8AD39BA3-17D9-49C3-8DFD-153980A26CE4].dbo.customers FROM [ERP_Demo].[dbo].[customers];
```

The procedure stops right after printing the `SELECT * INTO ... FROM [ERP_Demo].[dbo].[customers]` statement, returns **"Commands completed successfully"** with **no error message**, and leaves `[8AD39BA3-17D9-49C3-8DFD-153980A26CE4]` completely empty (`0` user tables in `sys.tables`).

---

### Step 13.2 — Forensic Diagnostics (Proving the Root Cause via DMVs & `msdb`)

Run these five diagnostic queries using only the standard `sqlchallenge` login:

#### Diagnostic 1 — Catch the Swallowed Error in `RING_BUFFER_EXCEPTION`
Because `create_challenge` catches exceptions without re-throwing (`THROW`/`RAISERROR`), check SQL Server's internal exception ring buffer (`SET QUOTED_IDENTIFIER ON;` is required for `.value()` XML methods):

```sql
SET QUOTED_IDENTIFIER ON;
GO

SELECT TOP 20
    DATEADD(ms, -1 * ((SELECT ms_ticks FROM sys.dm_os_sys_info) - rb.timestamp), GETDATE()) AS EventTimeUTC,
    CAST(rb.record AS XML).value('(//Exception/Error)[1]', 'int') AS ErrorNum,
    CAST(rb.record AS XML).value('(//Exception/Severity)[1]', 'int') AS Severity,
    CAST(rb.record AS XML).value('(//Exception/State)[1]', 'int') AS StateNum,
    m.text AS ErrorMsg
FROM sys.dm_os_ring_buffers rb
LEFT JOIN sys.messages m
    ON m.message_id = CAST(rb.record AS XML).value('(//Exception/Error)[1]', 'int')
   AND m.language_id = 1033
WHERE rb.ring_buffer_type = N'RING_BUFFER_EXCEPTION'
ORDER BY rb.timestamp DESC;
GO
```

**Findings:**
1. At the exact millisecond we ran `create_challenge` (`2026-12-02 07:43:06.790 UTC`), SQL Server logged **Error `208`** (Severity `16`, State `1`): `Invalid object name '%.*ls'.` — proving `SELECT * INTO ... FROM [ERP_Demo].[dbo].[customers]` threw Error 208 and was **silently swallowed** inside `create_challenge`'s `TRY...CATCH` block.
2. Every **60 seconds** (`07:36:17`, `07:37:17`, ..., `07:45:17`), SQL Server also logs **Error `913`** (`Could not find database ID %d. Database may not be activated yet or may be in transition.`)—showing a background process/job still trying to access the missing `ERP_Demo` database ID.

#### Diagnostic 2 — Check Server Uptime & Automated Weekly `ERP_Demo` Restore History
```sql
-- 1. Confirm SQL Server has NOT restarted recently
SELECT sqlserver_start_time FROM sys.dm_os_sys_info;

-- 2. Inspect ERP_Demo restore schedule, backup size, and exact physical file sizes
SELECT TOP 10
    r.restore_history_id,
    r.restore_date,
    r.destination_database_name,
    CAST(b.backup_size / 1073741824.0 AS DECIMAL(10, 2)) AS BackupSizeGB,
    CAST(b.compressed_backup_size / 1073741824.0 AS DECIMAL(10, 2)) AS CompressedGB,
    bf.logical_name,
    bf.file_type,
    CAST(bf.file_size / 1073741824.0 AS DECIMAL(10, 2)) AS FileSizeGB,
    rf.destination_phys_name
FROM msdb.dbo.restorehistory r
JOIN msdb.dbo.backupset b
    ON r.backup_set_id = b.backup_set_id
JOIN msdb.dbo.restorefile rf
    ON r.restore_history_id = rf.restore_history_id
LEFT JOIN msdb.dbo.backupfile bf
    ON b.backup_set_id = bf.backup_set_id
   AND rf.file_number = bf.file_number
WHERE r.destination_database_name = N'ERP_Demo'
ORDER BY r.restore_date DESC;
GO
```

**Findings:**
- **SQL Server Uptime:** Running continuously since `2026-10-23 03:19:40 UTC` (no crash/reboot caused `ERP_Demo` to vanish).
- **Weekly Sunday Midnight Restore Schedule:** `msdb.dbo.restorehistory` shows `ERP_Demo` is automatically restored (`WITH REPLACE`) every **Sunday at `00:00:00`–`00:00:01`**:
  - `2026-11-01 00:00:00.837` (ID `4105`) — Success
  - `2026-11-08 00:00:00.847` (ID `4106`) — Success
  - `2026-11-15 00:00:00.750` (ID `4107`) — Success
  - `2026-11-22 00:00:01.157` (ID `4108`) — **Last Successful Restore!**
  - **`2026-11-29 00:00:00`** — **COMPLETELY MISSING!** (SQL Server only writes to `restorehistory` when a restore succeeds.)
- **Exact Disk Footprint of `ERP_Demo`:**
  - `ERP_Demo_01.mdf` (Data): **`20.00 GB`** → `C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\ERP_Demo_01.mdf`
  - `ERP_Demo.ldf` (Log): **`0.25 GB`** → `C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\ERP_Demo.ldf`
  - **Total Disk Space Required on `C:\`: `20.25 GB`** (from a `7.54 GB` compressed / `18.44 GB` uncompressed `.bak` created `2025-01-07`).

#### Diagnostic 3 — Check Procedure & Plan Cache Evidence (`Nov 26` and `Nov 29`)
```sql
-- Check when sqlchallenge maintenance procedures last executed
SELECT
    ps.database_id,
    DB_NAME(ps.database_id) AS DbName,
    ps.object_id,
    ps.cached_time,
    ps.last_execution_time,
    ps.execution_count
FROM sys.dm_exec_procedure_stats ps
WHERE ps.database_id = DB_ID(N'sqlchallenge')
ORDER BY ps.last_execution_time DESC;

-- Check cached plan stats for ERP_Demo copies
SELECT TOP 10
    qs.last_execution_time,
    qs.execution_count,
    qs.last_rows,
    LEFT(REPLACE(REPLACE(st.text, CHAR(13), ' '), CHAR(10), ' '), 200) AS SqlSnippet
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
WHERE st.text LIKE N'%ERP_Demo%'
ORDER BY qs.last_execution_time DESC;
GO
```

**Findings:**
- **`sqlchallenge` procedure `object_id = 1842105603`** executed once at **`2026-11-29 00:00:01.723`** — confirming the Sunday midnight maintenance/restore job **did fire on Nov 29**, even though `restorehistory` has no successful restore for Nov 29!
- **`sys.dm_exec_query_stats`** still holds the cached plan from **Thursday `2026-11-26 12:14:57.567`**:
  `SELECT * INTO [3BB183D1-DE39-4097-815D-3FDD15A23372].dbo.customers FROM [ERP_Demo].[dbo].[customers];`
  with `execution_count = 8` and **`last_rows = 1,607,957`** — confirming `dbo.customers` copied cleanly on Nov 26!

#### Diagnostic 4 — The Smoking Gun: Check Disk Free Space via `sys.dm_os_volume_stats`
Because `sqlchallenge` has `VIEW SERVER STATE`, you can check the free space on `C:\` directly from **`master`** (whose `.mdf`/`.ldf` files live on the exact same `C:\...\MSSQL\DATA\` volume as `ERP_Demo`):

```sql
USE [master];
GO

SELECT
    df.file_id,
    df.name AS LogicalName,
    df.physical_name,
    vs.volume_mount_point,
    CAST(vs.total_bytes / 1073741824.0 AS DECIMAL(10, 2)) AS TotalGB,
    CAST(vs.available_bytes / 1073741824.0 AS DECIMAL(10, 2)) AS FreeGB
FROM sys.database_files df
CROSS APPLY sys.dm_os_volume_stats(DB_ID(), df.file_id) vs;
GO
```

**Observed Output (`2026-12-02`):**
| `LogicalName` | `physical_name` | `volume_mount_point` | `TotalGB` | `FreeGB` |
| :--- | :--- | :---: | :---: | :---: |
| `master` | `C:\Program Files\...\MSSQL\DATA\master.mdf` | `C:\` | **`125.73`** | **`19.65`–`19.85`** |
| `mastlog` | `C:\Program Files\...\MSSQL\DATA\mastlog.ldf` | `C:\` | **`125.73`** | **`19.65`–`19.85`** |

*(Meanwhile `tempdb` resides on `D:\tempdb\`—Azure's temporary SSD—while `master`, `msdb`, `sqlchallenge`, `voucher`, `ERP_Demo`, and every user challenge DB all share `C:\`.)*

#### Diagnostic 5 — Cleanup Note (Do Not Manually `DROP` Unless Done for the Day)
`sqlchallenge` maps your client session to a GUID database in an internal tracking table (`dbo.database_owner`) and automatically drops expired challenge databases via its daily `00:00:00` midnight cleanup job. If you manually `DROP DATABASE [<GUID>]` during the same day, `create_challenge` will still see the old GUID mapping and skip `CREATE DATABASE` until the midnight job cleans up the tracking table. Therefore, let the daily midnight cleanup job drop it—or only run `DROP DATABASE` when you are completely finished testing for the day.

---

### Step 13.3 — Complete Root Cause Timeline (Nov 22 → Nov 26 → Nov 29 → Dec 1)

| Date | What Happened on `sqlchallenges.germanywestcentral.cloudapp.azure.com` | Technical Explanation |
| :--- | :--- | :--- |
| **Sun, Nov 22 (`00:00:01`)** | Last successful weekly `ERP_Demo` restore (`restore_history_id = 4108`) | `C:\` still had just over `20.25 GB` free when the old `ERP_Demo` was replaced, so `ERP_Demo_01.mdf` (`20.00 GB`) + `ERP_Demo.ldf` (`0.25 GB`) restored cleanly. |
| **Thu, Nov 26 (Michael & Simon test)** | `ERP_Demo` visible; `dbo.customers` created with `1,607,957` rows; **`dbo.orders` = `0` records** | With `ERP_Demo` (`20.25 GB`) occupying `C:\` plus ongoing OS/SQL/challenge growth, `C:\` was down to its **last few hundred MB of free space**. `create_challenge` created the GUID DB (`64 MB` `.mdf` + `8 MB` `.ldf`) and copied `dbo.customers` (~`219 MB`, `1,607,957` rows). When copying `dbo.orders` (~`2.2M` rows, ~`296 MB` + transaction log autogrowth), **`C:\` hit disk exhaustion (`Error 1105` / `Error 9002`)**, rolled back the load into `dbo.orders`, and silently caught the error in `TRY...CATCH`—leaving `dbo.orders` with `0` rows! |
| **Sun, Nov 29 (`00:00:01`)** | Weekly maintenance proc (`object_id = 1842105603`) executes; **`ERP_Demo` vanishes** | The Sunday midnight job dropped `ERP_Demo` and tried `RESTORE DATABASE [ERP_Demo]` (`20.25 GB` required). Because other files on `C:\` had grown past `106 GB`, **`C:\` only had `~19.65 GB` free even AFTER dropping `ERP_Demo`!** `RESTORE` immediately aborted with **Error 3257** (*insufficient free space on volume `C:\`*), leaving `ERP_Demo` gone and unlogged in `msdb.dbo.restorehistory`. |
| **Tue, Dec 1 & Wed, Dec 2** | Neither `dbo.customers` nor `dbo.orders` is created; no error shown in SSMS | `ERP_Demo` no longer exists (`DB_ID(N'ERP_Demo') IS NULL`). `create_challenge` creates an empty GUID DB, hits **Error 208 (`Invalid object name 'ERP_Demo.dbo.customers'`)**, swallows it silently in `TRY...CATCH`, and exits cleanly with `0` tables. |

#### Why Were There No Online References?
- Because this is **not** a SQL Server bug or a known error in Uwe Ricken's T-SQL logic—it is a **live server-side disk-capacity outage on the hosted Azure VM (`C:\` full)**.
- Only the server owner (Uwe Ricken / `sqlchallenges@db-berater.de`) can resolve it by freeing space on `C:\` (or attaching/moving `MSSQL\DATA` to a dedicated Azure data disk) and re-running the `ERP_Demo` restore.
- **Direct Connection to Part 12:** This is a real-world textbook demonstration of **Step 12.2** (*why monitoring database/volume free space in production is critical*)—and also a classic lesson in **error handling**: never write a `TRY...CATCH` block in a provisioning script that swallows errors without `THROW;` or `RAISERROR`, because silent failures turn a 5-second diagnosis into a multi-day mystery!

---

### Step 13.4 — Local Lab Execution & Benchmarks: *SQL Challenge #1 – When the marketing department calls*
Because `ERP_Demo` is currently offline on the hosted Azure server, we downloaded Uwe Ricken's official `ERP_DEMO.BAK` (`6.16 GB`) from `https://www.db-berater.de/downloads/ERP_DEMO.BAK`, restored it locally onto `.\EXO`, and created an exact local **`SQLChallenge1`** replica matching `sqlchallenges.de` row-for-row!

**Business Requirements (Target Runtime `< 5` seconds on unindexed heaps):**
1. Only consider customers with **at least 3 orders in Q4 2022** (`2022-10-01` through `2022-12-31`).
2. Return the **TOP 10 customers** with the **most orders** in Q4 2022—**including all ties** at 10th place regardless of total sales (`TOP (10) WITH TIES`).
3. Calculate each winning customer's total sales using **only their last 3 orders from 2022**.

#### 1. Restore `ERP_Demo` Locally & Build the Exact `SQLChallenge1` Heap Replica (`.\EXO`)
```sql
USE [master];
GO

-- 1. Restore official ERP_Demo backup (11.00 GB data + 256 MB log; restored in 17.6s on .\EXO)
RESTORE DATABASE [ERP_Demo]
FROM DISK = N'C:\Exo\Database\ERP_DEMO.BAK'
WITH MOVE N'ERP_Demo'     TO N'C:\Exo\Database\ERP_Demo_01.mdf',
     MOVE N'ERP_Demo_log' TO N'C:\Exo\Database\ERP_Demo.ldf',
     REPLACE, RECOVERY, STATS = 20;
GO

-- 2. Create exact local replica of SQL Challenge #1 (two unindexed HEAP tables)
IF DB_ID(N'SQLChallenge1') IS NOT NULL
BEGIN
    ALTER DATABASE [SQLChallenge1] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE [SQLChallenge1];
END
CREATE DATABASE [SQLChallenge1];
GO

USE [SQLChallenge1];
GO

SELECT * INTO dbo.customers FROM ERP_Demo.dbo.customers;                                           -- 1,607,957 rows (268.01 MB HEAP)
SELECT * INTO dbo.orders    FROM ERP_Demo.dbo.orders
WHERE o_orderdate >= '2022-01-01' AND o_orderdate < '2023-01-01';                                  -- 2,275,781 rows (296.76 MB HEAP)
GO
```

#### 2. Solution A — Pure T-SQL Optimization (ZERO Indexes Added: `2,055 ms`)
Even **without creating a single index**, rewriting the query as a **single-pass `ROW_NUMBER()`** scan eliminates the `6,870,434`-read Table Spool (`Worktable`) and already beats Marketing's `< 5s` requirement:

```sql
USE [SQLChallenge1];
GO
SET STATISTICS IO, TIME ON;
GO

WITH RankedOrders AS
(
    SELECT
        o.o_custkey,
        o.o_orderdate,
        o.o_totalprice,
        ROW_NUMBER() OVER (
            PARTITION BY o.o_custkey
            ORDER BY o.o_orderdate DESC, o.o_orderkey DESC
        ) AS rn
    FROM dbo.orders AS o
    WHERE o.o_orderdate >= '2022-01-01'
      AND o.o_orderdate <  '2023-01-01'
),
TopQ4Customers AS
(
    SELECT TOP (10) WITH TIES
        r.o_custkey,
        SUM(CASE WHEN r.o_orderdate >= '2022-10-01' THEN 1 ELSE 0 END) AS OrdersInQ4_2022,
        SUM(CASE WHEN r.rn <= 3 THEN r.o_totalprice ELSE 0 END)        AS TotalSalesLast3Orders2022
    FROM RankedOrders AS r
    GROUP BY r.o_custkey
    HAVING SUM(CASE WHEN r.o_orderdate >= '2022-10-01' THEN 1 ELSE 0 END) >= 3
    ORDER BY OrdersInQ4_2022 DESC
)
SELECT
    c.c_custkey,
    c.c_name,
    t.OrdersInQ4_2022,
    t.TotalSalesLast3Orders2022
FROM TopQ4Customers AS t
INNER JOIN dbo.customers AS c
    ON c.c_custkey = t.o_custkey
ORDER BY
    t.OrdersInQ4_2022 DESC,
    t.TotalSalesLast3Orders2022 DESC;
GO
```

#### 3. Solution B — Optimal Covering Indexes + `TOP (10) WITH TIES` + `CROSS APPLY` (`61 ms`!)
Adding three narrow covering indexes turns 3.88M-row heap scans into instant B-tree seeks, dropping runtime to **61 milliseconds**:

```sql
USE [SQLChallenge1];
GO

CREATE UNIQUE CLUSTERED INDEX pk_customers
ON dbo.customers (c_custkey);

CREATE NONCLUSTERED INDEX ix_orders_orderdate_custkey
ON dbo.orders (o_orderdate, o_custkey);

CREATE NONCLUSTERED INDEX ix_orders_custkey_orderdate
ON dbo.orders (o_custkey, o_orderdate DESC, o_orderkey DESC)
INCLUDE (o_totalprice);
GO

SET STATISTICS IO, TIME ON;
GO

WITH TopQ4Customers AS
(
    SELECT TOP (10) WITH TIES
        o.o_custkey,
        COUNT_BIG(*) AS OrdersInQ4_2022
    FROM dbo.orders AS o
    WHERE o.o_orderdate >= '2022-10-01'
      AND o.o_orderdate <  '2023-01-01'
    GROUP BY o.o_custkey
    HAVING COUNT_BIG(*) >= 3
    ORDER BY OrdersInQ4_2022 DESC
)
SELECT
    c.c_custkey,
    c.c_name,
    t.OrdersInQ4_2022,
    s.TotalSalesLast3Orders2022
FROM TopQ4Customers AS t
INNER JOIN dbo.customers AS c
    ON c.c_custkey = t.o_custkey
CROSS APPLY
(
    SELECT SUM(last3.o_totalprice) AS TotalSalesLast3Orders2022
    FROM
    (
        SELECT TOP (3) o2.o_totalprice
        FROM dbo.orders AS o2
        WHERE o2.o_custkey = t.o_custkey
          AND o2.o_orderdate >= '2022-01-01'
          AND o2.o_orderdate <  '2023-01-01'
        ORDER BY o2.o_orderdate DESC, o2.o_orderkey DESC
    ) AS last3
) AS s
ORDER BY
    t.OrdersInQ4_2022 DESC,
    s.TotalSalesLast3Orders2022 DESC;
GO
```

#### 4. Verified Local Benchmark Results (`.\EXO` — `3,883,738` Total Rows)

| Execution Strategy | `customers` Reads | `orders` Reads | `Worktable` Reads | Total Logical Reads | CPU Time | Elapsed Time | `< 5s` SLA? |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline (`CROSS APPLY` on raw Heaps)** | `34,300` | `75,960` | `6,870,434` | `6,980,694` | `7,687 ms` | **`8,590 ms`** | Fail (`8.59s`) |
| **Solution A (Single-Pass `ROW_NUMBER()`, 0 Indexes)** | `34,300` | `37,980` | `0` | `72,280` | `1,937 ms` | **`2,055 ms`** | Pass (**4.2x faster**) |
| **Solution B (Covering Indexes + `CROSS APPLY`)** | **`39`** | **`1,840`** | **`0`** | **`1,879`** | **`47 ms`** | **`61 ms`** | **Pass (141x faster, 99.97% fewer reads!)** |

#### 5. Verified Output (13 Rows — 4-Way Tie at 10th Place with `38` Orders!)
All three approaches produced the exact same **13 rows** (proving why `TOP (10) WITH TIES` is essential—without `WITH TIES`, 3 of the 4 customers tied at 38 orders would have been arbitrarily dropped!):

| Rank | `c_custkey` | `c_name` | `OrdersInQ4_2022` | `TotalSalesLast3Orders2022` |
| :---: | :---: | :--- | :---: | :---: |
| 1 | `423881` | `Customer#000423881` | `46` | `504,849.15` |
| 2 | `1184546` | `Customer#001184546` | `46` | `314,227.08` |
| 3 | `105530` | `Customer#000105530` | `42` | `239,761.95` |
| 4 | `1160984` | `Customer#001160984` | `40` | `483,811.11` |
| 5 | `65102` | `Customer#000065102` | `40` | `425,000.22` |
| 6 | `940004` | `Customer#000940004` | `40` | `376,144.56` |
| 7 | `1206857` | `Customer#001206857` | `39` | `578,810.05` |
| 8 | `397463` | `Customer#000397463` | `39` | `532,153.65` |
| 9 | `817556` | `Customer#000817556` | `39` | `220,096.56` |
| 10 (tie) | `131146` | `Customer#000131146` | `38` | `810,301.47` |
| 10 (tie) | `252344` | `Customer#000252344` | `38` | `697,377.36` |
| 10 (tie) | `447800` | `Customer#000447800` | `38` | `404,200.97` |
| 10 (tie) | `45377` | `Customer#000045377` | `38` | `365,784.63` |

---

## Part 14: `SQL.Challenges.LinkedServer` — Linked Server Setup, PUSH vs. PULL Performance & Azure Limitations

**Context (from Michael's email):**
> *"Use system stored procedures `sp_addlinkedserver` and `sp_addlinkedsrvlogin` to define a linked server between the Azure SQL instance and your local SQL instance. Now you can insert data directly into a pre-defined Azure database table from your local `[ERP_demo]` database."*
>
> **PUSH method:** *"The problem is that the process (`INSERT INTO ...`) is super slow! But you do get to define and test a linked server setup."*
>
> **Quote:** *"For SQL Server Linked Servers, the PULL method is consistently faster and more efficient than the PUSH method. PULL Method: The local server executes a query on the remote server (e.g., `SELECT * FROM [Remote]...`) and pulls the result set in a single batch."*
>
> **Catch:** *"BUT we cannot create a linked server (to pull data) on the Azure SQL instance!"*

---

### Step 14.1 — Define & Test the Linked Server on Your Local SQL Instance (`.\EXO`)

> [!IMPORTANT]
> Run all Linked Server creation and test scripts on your **local** SQL Server 2025 instance (**`EXOPI-908\EXO`** / `.\EXO`) as `sysadmin`, **NOT** on the remote `sqlchallenges` server.

#### 1. Check Available OLE DB Providers on SQL Server 2025
On SQL Server 2025 (`EXOPI-908\EXO`), legacy `SQLNCLI` / `SQLNCLI11` providers are deprecated and not installed. Check which Microsoft OLE DB providers exist first:

```sql
EXEC master.dbo.sp_enum_oledb_providers;
GO
```

On `EXOPI-908\EXO`, the available SQL Server drivers are **`MSOLEDBSQL`** and **`MSOLEDBSQL19`** (*Microsoft OLE DB Driver 19 for SQL Server*). Because **`MSOLEDBSQL19`** enforces encryption by default (`Encrypt=Yes`), explicitly supply `TrustServerCertificate=Yes;` in `@provstr` so the TLS handshake succeeds against `sqlchallenges.germanywestcentral.cloudapp.azure.com,1433`.

#### 2. Create the Linked Server (`sp_addlinkedserver`) & Login Mapping (`sp_addlinkedsrvlogin`)
Notice the **`GO`** batch separators below—they are required so SQL Server registers `[SQLCHALLENGES_AZURE]` in `sys.servers` before compiling queries that reference it.

```sql
USE [master];
GO

-- Clean up if re-running this script
IF EXISTS (SELECT 1 FROM sys.servers WHERE name = N'SQLCHALLENGES_AZURE')
BEGIN
    EXEC master.dbo.sp_dropserver
        @server     = N'SQLCHALLENGES_AZURE',
        @droplogins = N'droplogins';
END
GO

-- 1. Define the Linked Server pointing to the Azure SQL VM
EXEC master.dbo.sp_addlinkedserver
    @server     = N'SQLCHALLENGES_AZURE',
    @srvproduct = N'',
    @provider   = N'MSOLEDBSQL19',
    @datasrc    = N'sqlchallenges.germanywestcentral.cloudapp.azure.com,1433',
    @provstr    = N'Encrypt=Yes;TrustServerCertificate=Yes;';
GO

-- 2. Map local logins to the remote SQL Authentication login
EXEC master.dbo.sp_addlinkedsrvlogin
    @rmtsrvname  = N'SQLCHALLENGES_AZURE',
    @useself     = N'False',
    @locallogin  = NULL, -- Applies to all local logins not explicitly mapped
    @rmtuser     = N'sqlchallenge',
    @rmtpassword = N'sqlchallenge#2025!';
GO

-- 3. Enable Data Access and RPC Out (allows distributed queries & remote EXEC)
EXEC master.dbo.sp_serveroption @server = N'SQLCHALLENGES_AZURE', @optname = N'data access', @optvalue = N'true';
EXEC master.dbo.sp_serveroption @server = N'SQLCHALLENGES_AZURE', @optname = N'rpc',         @optvalue = N'true';
EXEC master.dbo.sp_serveroption @server = N'SQLCHALLENGES_AZURE', @optname = N'rpc out',     @optvalue = N'true';
GO
```

#### 3. Test Connectivity & Inspect Remote Databases
```sql
-- 1. Built-in Linked Server connectivity test (returns silently on success)
EXEC master.dbo.sp_testlinkedserver @servername = N'SQLCHALLENGES_AZURE';
GO

-- 2. Verify remote server identity and visible databases via OPENQUERY
SELECT * FROM OPENQUERY([SQLCHALLENGES_AZURE], N'
    SELECT @@SERVERNAME AS RemoteServer, SUSER_SNAME() AS RemoteLogin;
');

SELECT * FROM OPENQUERY([SQLCHALLENGES_AZURE], N'
    SELECT database_id, name, state_desc
    FROM sys.databases
    ORDER BY database_id;
');
GO
```

**Verified Output (`EXOPI-908\EXO` → `sqlchallenges`):**
- `RemoteServer`: `sqlchallenges`
- `RemoteLogin`: `sqlchallenge`

#### What It Achieves
Registers `[SQLCHALLENGES_AZURE]` in `master.sys.servers` and stores the encrypted remote credential mapping in `sys.linked_logins`, allowing `EXOPI-908\EXO` to query and push data to `sqlchallenges` using four-part names (`[SQLCHALLENGES_AZURE].[Database].[Schema].[Table]`) or `OPENQUERY`.

#### Key Learnings & Intentional Traps
- **Trap 1 (`Msg 7202` — Missing `GO`):** Calling `sp_addlinkedserver` and referencing `[SQLCHALLENGES_AZURE]` in the *same* T-SQL batch fails at compile time with `Msg 7202: Could not find server 'SQLCHALLENGES_AZURE' in sys.servers.` Always place `GO` after `sp_addlinkedserver`.
- **Trap 2 (`MSOLEDBSQL19` TLS Certificate Error):** Using `MSOLEDBSQL19` without `TrustServerCertificate=Yes;` fails when the remote server uses a self-signed or untrusted certificate. Passing `@srvproduct = N''` lets you specify `@provider = N'MSOLEDBSQL19'` and `@provstr` freely (whereas `@srvproduct = N'SQL Server'` forbids custom `@provstr` and requires `@server` to equal the exact network address).
- **Security Note:** Mapping `@locallogin = NULL` with `@useself = N'False'` means *any* login on your local instance can use the `sqlchallenge` remote credentials. In production, map specific local logins instead of `NULL`.

---

### Step 14.2 — Test the **PUSH** Method from Local `[ERP_Demo]` to Azure

> [!WARNING]
> **Start with a small batch (e.g., `TOP (1000)` rows)!** Do **not** run an unfiltered `INSERT INTO ... SELECT * FROM [ERP_Demo].[dbo].[customers]` (`1,607,957` rows) or `[dbo].[orders]` (`27,725,897` rows) over a Linked Server **PUSH**—over a WAN link it can take hours and saturate Azure `C:\` disk space (which only had `~19.65 GB` free in Part 13).

#### 1. Create (or Find) Your Azure Challenge Database & Target Table
Right now, `sqlchallenges` only has `master`, `tempdb`, `model`, `msdb`, `sqlchallenge`, and `voucher` (you do **not** have access to `voucher`, and `<YourAzureChallengeDB>` is a placeholder you must replace with your actual Azure database name).

First, run `create_challenge` on `sqlchallenges` so it provisions your personal GUID database (where `sqlchallenge` is `db_owner`), then check its exact GUID name:

```sql
-- 1A. Provision your personal GUID database on Azure (skip if you already created one today)
-- (Or run EXEC [sqlchallenge].[dbo].[create_challenge] directly in an SSMS tab connected to sqlchallenges)
EXEC [SQLCHALLENGES_AZURE].[sqlchallenge].[dbo].[create_challenge]
    @challenge_name = N'SQL Challenge #1 – When the marketing department calls';
GO

-- 1B. Copy the GUID database name returned here (e.g. AD1C6783-CE6D-4F06-BCA3-C94F2FD3F1C4)
SELECT * FROM OPENQUERY([SQLCHALLENGES_AZURE], N'
    SELECT name AS YourAzureChallengeDB, create_date
    FROM sys.databases
    WHERE database_id > 4
      AND name NOT IN (''sqlchallenge'', ''voucher'')
    ORDER BY create_date DESC;
');
GO
```

> [!NOTE]
> Even if step **1A** prints `Msg 3930` from `trg_database_owner_ins` (due to `ERP_Demo` missing on `sqlchallenges` / RPC transaction state), the `CREATE DATABASE [<GUID>]` and `ALTER ROLE [db_owner] ADD MEMBER [sqlchallenge]` steps already succeeded—if step **1B** returns your GUID database, proceed straight to **1C** and **2**.

Next, create `dbo.customers_push_test` inside that GUID database (this snippet **automatically** targets your newly created GUID database—no manual copy-paste needed for table creation!):

```sql
-- 1C. Create dbo.customers_push_test inside your Azure GUID database
EXEC (N'
DECLARE @DbName SYSNAME;
SELECT TOP (1) @DbName = name
FROM sys.databases
WHERE database_id > 4
  AND name NOT IN (N''sqlchallenge'', N''voucher'')
  AND HAS_DBACCESS(name) = 1
ORDER BY create_date DESC;

IF @DbName IS NULL
    THROW 50001, N''No Azure challenge GUID database found. Run create_challenge first.'', 1;

DECLARE @Sql NVARCHAR(MAX) = N''
USE '' + QUOTENAME(@DbName) + N'';
IF OBJECT_ID(N''''dbo.customers_push_test'''', N''''U'''') IS NULL
CREATE TABLE dbo.customers_push_test (
    c_custkey    BIGINT       NOT NULL,
    c_mktsegment CHAR(10)     NULL,
    c_nationkey  INT          NOT NULL,
    c_name       VARCHAR(25)  NULL,
    c_address    VARCHAR(40)  NULL,
    c_phone      CHAR(15)     NULL,
    c_acctbal    MONEY        NULL,
    c_comment    VARCHAR(118) NULL
);'';
EXEC (@Sql);
SELECT @DbName AS TargetAzureDatabase;
') AT [SQLCHALLENGES_AZURE];
GO
```

#### 2. Execute the **PUSH** `INSERT` from Local `[ERP_Demo]` & Measure Timing
Replace `<YourAzureChallengeDB>` below with the exact GUID printed in step **1B / 1C** (for example, `[8AD39BA3-17D9-49C3-8DFD-153980A26CE4]`):
```sql
USE [ERP_Demo];
GO

SET STATISTICS TIME, IO ON;
GO

-- PUSH Method: Local instance pushes rows across the Linked Server to Azure
INSERT INTO [SQLCHALLENGES_AZURE].[<YourAzureChallengeDB>].[dbo].[customers_push_test]
(
    c_custkey, c_mktsegment, c_nationkey, c_name,
    c_address, c_phone, c_acctbal, c_comment
)
SELECT TOP (1000)
    c_custkey, c_mktsegment, c_nationkey, c_name,
    c_address, c_phone, c_acctbal, c_comment
FROM [ERP_Demo].[dbo].[customers];
GO

SET STATISTICS TIME, IO OFF;
GO

-- Verify the pushed rows arrived on Azure
SELECT COUNT(*) AS RemoteRowCount
FROM [SQLCHALLENGES_AZURE].[<YourAzureChallengeDB>].[dbo].[customers_push_test];
GO
```

---

### Step 14.3 — Why **PUSH** Is Super Slow vs. **PULL** (and Why Azure Can't PULL)

#### 1. Technical Comparison: **PUSH** vs. **PULL** over Linked Servers

| Aspect | **PUSH Method** (`INSERT INTO [Remote]... SELECT FROM [Local]`) | **PULL Method** (`INSERT INTO [Local]... SELECT FROM [Remote]`) |
| :--- | :--- | :--- |
| **Direction** | Local server pushes rows outward to remote server | Local server pulls rows inward from remote server |
| **Execution Pattern** | **Row-by-row (RBAR) / small cursor-style RPC `INSERT`s** over OLE DB (`IRowsetChange` / parameterized `INSERT`s) | **Single set-based `SELECT` batch** streamed over TDS (`OPENQUERY` or 4-part `SELECT`) into a local bulk/set `INSERT` |
| **Network Round-Trips** | Extremely high — frequent round-trips + acknowledgments across WAN latency (`local` $\leftrightarrow$ `germanywestcentral`) | Minimal — remote server streams rows continuously in large TDS packets |
| **Transaction & Logging Overhead** | Remote server executes individual row/small-batch inserts with high log-flush overhead | Receiving server writes locally in a single transaction (can use `TABLOCK` / minimal logging if eligible) |
| **Throughput** | **Super slow** (hundreds of rows/sec over WAN) | **Orders of magnitude faster** (tens/hundreds of thousands of rows/sec) |

If the flow were reversed (pulling from Azure into local `.\EXO`), the **PULL** pattern looks like this (replace `<YourAzureChallengeDB>` with your GUID database name, e.g. `AD1C6783-CE6D-4F06-BCA3-C94F2FD3F1C4`):
```sql
-- Example of the fast PULL method (local pulls from remote in a single batch)
USE [ERP_Demo];
GO

SELECT TOP (1000) *
INTO dbo.LocalCopy
FROM OPENQUERY([SQLCHALLENGES_AZURE], N'SELECT * FROM [<YourAzureChallengeDB>].[dbo].[customers_push_test];');
GO
```

#### 2. Why We **Cannot** Create a Linked Server on the Azure SQL Instance to PULL
There are **two** distinct reasons—one specific to the hosted `sqlchallenges` lab server, and one architectural to Azure & networking:

1. **Permission Barrier on `sqlchallenges` (Hosted Azure SQL VM):**
   - Checking `sys.fn_my_permissions(NULL, 'SERVER')` on `sqlchallenges` confirms the `sqlchallenge` login only holds 15 read/trace permissions (`CONNECT SQL`, `VIEW SERVER STATE`, `VIEW ANY DATABASE`, `CREATE ANY EVENT SESSION`, etc.).
   - Running `sp_addlinkedserver` requires **`sysadmin`**, **`setupadmin`**, or **`ALTER ANY LINKED SERVER`**, none of which are granted to `sqlchallenge`, so creating a linked server on `sqlchallenges` is denied by server permissions.
2. **Azure SQL Architecture & Inbound Network Barrier (Even Outside This Lab):**
   - **Azure SQL Database (PaaS Single DB)** does **not** support Linked Servers at all (`sp_addlinkedserver` is unavailable; cross-DB queries require **Elastic Query** / `EXTERNAL DATA SOURCE`, and only **Azure SQL Managed Instance** supports Linked Servers).
   - **NAT / Firewall:** Even if you had `sysadmin` on an Azure SQL VM, an Azure cloud server cannot open an inbound TCP connection to port `1433` on your personal laptop (`EXOPI-908\EXO`) behind home/corporate NAT and Windows Firewall without a VPN/tunnel or exposing your local SQL Server to the public internet.

---

### Step 14.4 — Real-World Solution: Fast Bulk Upload *to* Azure (`bcp` / `SqlBulkCopy`)

When you need to move large tables (`1.6M`–`27.7M` rows from `[ERP_Demo]`) **from on-prem/local into Azure** and cannot PULL from Azure, **never use a Linked Server PUSH**. Instead, use the **TDS Bulk Copy protocol** (`bcp.exe` or PowerShell `SqlBulkCopy`), which streams batches from the client into Azure in a single bulk stream:

```powershell
# PowerShell SqlBulkCopy example using built-in System.Data.SqlClient
# (Replace <YourAzureChallengeDB> with your GUID database name, e.g. AD1C6783-CE6D-4F06-BCA3-C94F2FD3F1C4)
$srcConn = New-Object System.Data.SqlClient.SqlConnection "Server=.\EXO;Database=ERP_Demo;Integrated Security=True;TrustServerCertificate=True;"
$dstConnStr = "Server=sqlchallenges.germanywestcentral.cloudapp.azure.com,1433;Database=<YourAzureChallengeDB>;User Id=sqlchallenge;Password=sqlchallenge#2025!;Encrypt=True;TrustServerCertificate=True;"

$srcConn.Open()
$cmd = $srcConn.CreateCommand()
$cmd.CommandText = "SELECT TOP (50000) * FROM dbo.customers;"
$reader = $cmd.ExecuteReader()

$bulk = New-Object System.Data.SqlClient.SqlBulkCopy($dstConnStr, [System.Data.SqlClient.SqlBulkCopyOptions]::TableLock)
$bulk.DestinationTableName = "dbo.customers_push_test"
$bulk.BatchSize = 10000
$bulk.BulkCopyTimeout = 300
$bulk.WriteToServer($reader)

$bulk.Close()
$reader.Close()
$srcConn.Close()
```

Or using **`bcp.exe`** directly from PowerShell (`-u` trusts the server TLS certificate in ODBC 18+):
```powershell
bcp "SELECT TOP (50000) * FROM ERP_Demo.dbo.customers" queryout "$env:TEMP\customers_50k.dat" -S ".\EXO" -T -u -n
bcp "dbo.customers_push_test" in "$env:TEMP\customers_50k.dat" -S "sqlchallenges.germanywestcentral.cloudapp.azure.com,1433" -d "<YourAzureChallengeDB>" -U "sqlchallenge" -P "sqlchallenge#2025!" -u -n -b 10000
Remove-Item "$env:TEMP\customers_50k.dat" -Force
```

---

### Step 14.5 — Cleanup (Drop the Test Table & Linked Server When Finished)

Once you finish testing, remove the test table on Azure (if created) and drop the Linked Server + login mapping from `.\EXO`:

```sql
-- 1. Optional: Drop your test table on Azure
EXEC (N'
USE [<YourAzureChallengeDB>];
DROP TABLE IF EXISTS dbo.customers_push_test;
') AT [SQLCHALLENGES_AZURE];
GO

-- 2. Drop the Linked Server and its stored login mappings from .\EXO
USE [master];
GO

IF EXISTS (SELECT 1 FROM sys.servers WHERE name = N'SQLCHALLENGES_AZURE')
BEGIN
    EXEC master.dbo.sp_dropserver
        @server     = N'SQLCHALLENGES_AZURE',
        @droplogins = N'droplogins';
END
GO
```

---

## Part 15: `Database.Recap.Questions v1.0` — Gap-Fill Theory & Hands-On Labs

This section covers **only the uncovered questions** from `Database.Recap.Questions v1.0.txt` so there is zero duplication with earlier parts.

> **Already Covered Elsewhere in This Repository (Cross-Reference):**
> - **Instance limits (`50`), Patching (`CU`s + `GDR`s), Browser Service (`UDP 1434`), Windows vs. SQL Auth & Client Troubleshooting:** [Part 3](#part-3-sqlmisc1--theory--troubleshooting-questions)
> - **System-Versioned Temporal / History Tables (Loop + `AdventureWorksLT2022` Demo):** [Part 8](#part-8-system-versioned-temporal-tables-adventureworkslt2022-history-table)
> - **`TempDB` Access, Query Design Advice, Multiple Files, Speedups, `MAXSIZE`, and SQL 2025 Resource Governor (`GROUP_MAX_TEMPDB_DATA_MB`):** [Part 9](#part-9-tempdb-architecture-sizing-file-placement--governance)
> - **12-Month IT-Revision Unplanned Restart & Recovery Time Audit Report:** [Part 10](#part-10-it-revision-compliance-report--unplanned-restarts--recovery-time-12-month-audit)

---

### Step 15.1 — Server Architecture, Service Management & `sa` Security

#### 1. Describe a SQL Server Instance in One Sentence
- A **SQL Server instance** is an isolated installation of the Database Engine (and its associated Windows service, system databases `master`/`model`/`msdb`/`tempdb`, memory/CPU allocation, and security principals) that manages its own user databases independently of any other instance on the same host.

#### 2. Administrative Service Management & Why One Method Is Preferred
| Tool / Method | How It Works | Verdict |
| :--- | :--- | :--- |
| **SQL Server Configuration Manager** (`SQLServerManager*.msc`) | Native SQL management console that controls services (`MSSQL$EXO`, `SQLAgent$EXO`, `SQLBrowser`), startup parameters (`-m`, `-T`), and network protocols (`TCP/IP`, `Shared Memory`). | **De facto preferred tool!** |
| **`services.msc`** (Windows Services) | Generic OS service GUI; can start/stop/restart services, **but** should not be used to change service accounts or passwords. | Safe for simple start/stop only |
| **SSMS (Object Explorer)** | Right-click instance/SQL Agent $\rightarrow$ *Start / Stop / Restart* (cannot start a stopped SQL Engine if you aren't connected). | Convenient for Agent / restarts |
| **PowerShell / `sc.exe` / `net start`** | Scripted automation (`Restart-Service 'MSSQL$EXO' -Force`). | Great for automation scripts |

- **Why SQL Server Configuration Manager is preferred:** Whenever you change a SQL Server **service account or password**, SQL Server Configuration Manager automatically updates the Windows **security SID/ACL permissions** on `.mdf`/`.ldf`/backup folders, **registry keys**, **Kerberos SPN** registration permissions, and **Windows Server Failover Cluster** checkpoints. Changing service credentials inside `services.msc` skips those internal permissions and commonly breaks SQL Server startup or Always On / Agent connectivity.

#### 3. What Port Number Does the SQL Engine Listen On?
- A **Default Instance** (`MSSQLSERVER`) listens on static **TCP port `1433`** by default.
- A **Named Instance** (such as `.\EXO`) uses a **dynamic TCP port** assigned at startup by default (resolved via the SQL Server Browser Service on **UDP `1434`**) unless pinned to a static port in SQL Server Configuration Manager. *(Dedicated Admin Connection uses TCP `1434` by default).*

#### 4. The `sa` Login (`sysadmin`) — Permissions, Disabling & Non-Production Use
- **Permissions:** The built-in **`sa`** (System Administrator) login is a permanent member of the **`sysadmin`** fixed server role—it bypasses all database-level permission checks, can read/modify/drop any database or login, reconfigure server settings (`sp_configure`), and execute OS commands via `xp_cmdshell` (if enabled).
- **Why disabling `sa` is recommended:**
  1. **`sa` is the #1 brute-force target** because every automated SQL attack knows the exact username `sa` exists.
  2. **Breaks auditing & accountability:** If multiple DBAs or apps share `sa`, logs (`ERRORLOG`, `sys.dm_exec_sessions`, Default Trace) cannot tell *which* person made a destructive change.
- **Would you use `sa` in a non-production Test scenario?**
  - **No** (except during initial bootstrap if no Windows admin exists yet). Even in Test/QA, applications and developers should run with the **same least-privilege AD/SQL accounts** planned for Production (`db_datareader` / `db_datawriter` / scoped stored-proc `EXECUTE`). Testing with `sa` hides missing permissions (`Msg 229`), broken schemas, and cross-DB ownership bugs until the night you deploy to Production.

---

### Step 15.2 — Backup Strategy, `master` Loss, One-Time Restore & Backup Traps

#### 1. Production Backup Schedule & What Files Need Backing Up
| Cadence | What Runs | Files / Objects Backed Up |
| :--- | :--- | :--- |
| **Every 15 min (Business Hours) / Hourly** | **Transaction Log Backup (`LOG`)** on `FULL` recovery DBs | `.trn` — transaction log records since the last log backup (enables Point-in-Time recovery). |
| **Daily (Nightly, e.g. `23:00`)** | **Differential Backup (`DIFF`)** + **System DB Full Backups** (`master`, `model`, `msdb`) | `.dif` for large DBs (or Daily `FULL` for small/medium DBs) + `master`/`model`/`msdb` `.bak`. |
| **Weekly (e.g. Sunday `01:00`)** | **Full Backup (`FULL`)** of all user & system databases | `.bak` — complete self-contained baseline (and restarts the Differential base). |
| **Monthly (1st / Last Sunday)** | **Archive Full Backup (`COPY_ONLY` or Long-Term Copy)** | Self-contained `.bak` copied to long-term compliance storage without resetting the weekly Diff chain. |
| **On Creation / Change (Critical!)** | **Encryption Keys & Certificates** | **Service Master Key (SMK)**, **Database Master Key (DMK)**, **TDE / Backup Certificates + Private Keys** (`.cer` + `.pvk`), plus SSIS/SQL Agent config & Linked Server scripts. *(Without the TDE certificate, a `.bak` is completely unrecoverable!)* |

#### 2. Where to Store Backups & For How Long (Months)
- **Professional Storage Rule (3-2-1 Rule):** **Never** store backups exclusively on the same physical disk or server as the live `.mdf`/`.ldf` files (a storage failure or ransomware attack would destroy both database and backups together). Write backups to a **dedicated off-host backup share / NAS / SAN snapshot or immutable object storage (e.g., Azure Blob / S3 Object Lock)**, with an off-site / air-gapped copy.
- **Retention Period (Months):**
  - *Operational quick-restore tier:* **1 month (30 days)** of Full/Diff/Log chains on fast storage.
  - *Monthly compliance archive tier:* **12 months** (standard IT-revision baseline), or **60–84 months (5–7 years)** in regulated finance/healthcare/ERP environments (aligned with GDPR / bookkeeping laws).

#### 3. Recovering If You Lose the `master` System Database
1. **If you have a current `master` backup (Standard Recovery):**
   - Stop **SQL Server Agent** (and apps) so nothing steals the single connection.
   - Start the SQL Engine in **Single-User Mode** (`-m"SQLCMD"`) via SQL Server Configuration Manager or elevated CMD (`sqlservr.exe -s EXO -m"SQLCMD"`).
   - Connect locally via `sqlcmd` and run:
     ```sql
     RESTORE DATABASE [master]
     FROM DISK = N'\\BackupServer\SQL\master_latest.bak'
     WITH REPLACE;
     GO
     ```
   - Remove `-m`, restart the SQL Engine normally, and verify logins, linked servers, and database states (`msdb`/`model` if also damaged).
2. **If you have NO usable `master` backup (Worst-Case Rebuild):**
   - Run SQL Server media `Setup.exe /QUIET /ACTION=REBUILDDATABASE /INSTANCENAME=EXO /SQLSYSADMINACCOUNTS="BUILTIN\Administrators" /SAPWD="..."` to recreate blank system databases.
   - Re-apply the **exact same Cumulative Update (CU)** that was installed prior to the crash so system table schemas match user databases.
   - Re-attach or restore `msdb`/`model` and all user databases, then recreate missing logins/linked servers.

#### 4. How Can You Be Certain a Backup File Actually Works?
- **`RESTORE VERIFYONLY`** only checks the backup header and page checksums (`WITH CHECKSUM`)—it does **not** prove the database can come online cleanly or pass integrity checks.
- **The only 100% proof** is an **automated scheduled Test Restore (`RESTORE DATABASE ...` onto a separate Test/Validation server) followed immediately by `DBCC CHECKDB (...) WITH NO_INFOMSGS, ALL_ERRORMSGS`**. *(Bonus: verifying test restores also validates your documented RTO/recovery procedures.)*

#### 5. Can Clients Use the Database While a Backup Runs?
- **Yes — SQL Server backups are fully online operations.** Clients can continue executing `SELECT`, `INSERT`, `UPDATE`, and `DELETE` while a `FULL`, `DIFFERENTIAL`, or `LOG` backup runs.
- **How it works:** SQL Server reads allocated data extents directly from disk and simultaneously records any pages modified *during* the backup from the transaction log up to the final backup LSN so the restored database is transactionally consistent. The only client impact is **extra read/write disk I/O (and brief latch/buffer churn)**—never table locks.

#### 6. Who Can Restore SQL Server Backups & Securing a One-Time Manual T-SQL Restore
- **Who can restore by default:**
  - **`sysadmin`** fixed server role (any database, any server).
  - **`dbcreator`** fixed server role (can restore and *create new* databases).
  - **`db_owner`** fixed database role (can **only** overwrite an *already-existing* database where they are `db_owner`, and cannot create a brand-new DB or restore over another database).
- **Scenario — A normal user must run a one-time manual T-SQL restore safely:**
  - **Never** grant `sysadmin` or leave `dbcreator` permanently enabled!
  - **Best Practice (Certificate-Signed Stored Procedure + Immediate Revoke / Expiry):**
    1. Create a **dedicated, parameterized stored procedure** in `master` (e.g., `dbo.usp_OneTimeRestore_TargetDB`) containing the exact `RESTORE DATABASE ... FROM DISK = ... WITH REPLACE` statement (no dynamic arbitrary file paths or SQL injection).
    2. Create a **Certificate** in `master`, create a certificate-mapped login granted only the minimum required role (`dbcreator` / `ALTER ANY DATABASE`), and **sign the procedure** (`ADD SIGNATURE`) with that certificate (`COUNTER SIGNATURE` / certificate login holds privilege, not the caller!).
    3. Grant `EXECUTE` on that single procedure to the normal user (`GRANT EXECUTE ON dbo.usp_OneTimeRestore_TargetDB TO [Domain\NormalUser]`).
    4. Have the procedure **self-revoke** (`REVOKE EXECUTE ...`) or drop itself immediately after `RESTORE DATABASE` succeeds—giving zero persistent elevated server permissions before or after that single restore.

#### 7. Are Backup Files Encrypted by Default in SQL Server 2025?
- **No.** Backups (`BACKUP DATABASE`) are **unencrypted by default**—anyone with read access to the `.bak` file on disk/share can restore it onto their own SQL instance unless you configure:
  - **Transparent Data Encryption (TDE)** on the database (encrypts data at rest and backups automatically), **or**
  - **Native Backup Encryption** (`BACKUP DATABASE ... WITH ENCRYPTION (ALGORITHM = AES_256, SERVER CERTIFICATE = [...])`).

#### 8. `CHECKDB` Finds Two Corrupted Databases on the Same Instance Within One Week — What Does That Tell You?
- Two independent databases corrupting on the same host within 7 days is almost **never a coincidence or T-SQL/user bug**—it is a flashing red alarm for a **shared underlying hardware, storage, or I/O subsystem failure**:
  - Failing RAID controller / SAN cache battery / HBA firmware bug
  - Bad NVMe/SSD blocks or failing storage path/cabling
  - Faulty server RAM (bit flips without ECC) or unstable power/unclean shutdowns
  - Antivirus / filter driver corrupting open `.mdf`/`.ldf` handles
- **Action:** Treat it as an emergency infrastructure incident—check Windows `System` Event Logs (disk/Storport/NTFS warnings), storage health telemetry, and prepare clean off-host backups before restoring onto known-healthy storage.

#### 9. Switched `SIMPLE` → `FULL` + Daily Transaction Log Backups: Can You Do Point-in-Time Recovery Now?
- **No — not until you take a base `FULL` backup!**
- Switching from `SIMPLE` to `FULL` **does not start the transaction log chain**. SQL Server remains in **"pseudo-simple"** mode until the **first non-`COPY_ONLY` `FULL` database backup** completes. Running `BACKUP LOG` beforehand fails with **`Msg 4214` (*"BACKUP LOG cannot be performed because there is no current database backup."*)**.

#### 10. Does SQL Server Accept File Extensions Other Than `.bak`?
- **Yes.** Extensions such as `.bak` (full), `.dif` (differential), and `.trn` (log) are **purely DBA naming conventions**. SQL Server reads the internal Microsoft Tape Format (**MTF**) binary header inside the file—it works identically if you name a backup `.sqlbak`, `.bkp`, `.dat`, or omit an extension altogether.

---

### Step 15.3 — `CHECKDB` Scheduling, Indexing, `nvarchar(max)`, `.ldf` & `SELECT @@VERSION`

#### 1. `DBCC CHECKDB` Frequency, Timing & Client Concurrency
- **How often & what time of day:** Run `DBCC CHECKDB` **daily** if your maintenance window allows (or **at least weekly**, e.g., Sunday `01:00–05:00`) during **off-peak hours**. For multi-terabyte VLDBs where `CHECKDB` exceeds the maintenance window, offload `CHECKDB` daily onto a **restored backup validation server** (as already practiced via your automated `CheckDB` job in Part 6).
- **Can clients use the database while `DBCC CHECKDB` runs?** **Yes.** `DBCC CHECKDB` creates a hidden, read-only internal **Database Snapshot** (`WITH TABLERESULTS`/online check) so queries and writes continue normally—only **CPU, disk reads, and `tempdb` usage** increase while it runs.

#### 2. Database Indexes — Purpose, Clustered vs. Non-Clustered, Fastest Index & Trade-offs
- **Purpose:** Indexes organize key columns into balanced **B-Tree** structures so SQL Server locates matching rows in **`O(log N)`** seeks instead of scanning millions of pages (`Table Scan` / `Clustered Index Scan`).
- **Clustered vs. Non-Clustered Index:**
  - **Clustered Index:** **IS** the physical table data itself sorted in key order on the leaf pages (`1` maximum per table). No extra pointer lookup is needed once the leaf page is reached.
  - **Non-Clustered Index:** A **separate B-Tree structure** storing the indexed column(s) + a **row locator** (the Clustered Index Key if a clustered index exists, or a `RID` physical page:slot pointer if the table is a Heap). Up to `999` per table. If columns aren't covered (`INCLUDE`), SQL Server performs an extra **Key Lookup** back to the clustered index.
- **Fastest row-store index:** A **Unique Clustered Index** (or narrow **Covering Unique Non-Clustered Index**) on an equality predicate (`WHERE ID = @id`) — SQL Server traverses 3–4 B-Tree levels directly to the exact 8 KB page with zero key lookups and stops immediately after 1 row (`Unique Seek`).
- **Why databases aren't filled with indexes on every column:**
  1. **Write Amplification:** Every `INSERT`, `UPDATE`, and `DELETE` must synchronously update **every index** on that table (slowing OLTP writes and inflating transaction log generation).
  2. **Storage & Backup Bloat:** Indexes can easily double or triple database `.mdf` size, backup duration, and Buffer Pool RAM consumption.
  3. **Maintenance & Lock/Latch Overhead:** Larger index rebuilds, more statistics maintenance, and higher deadlock surface area.

#### 3. Downside of Declaring Every Character Column as `nvarchar(max)`
1. **Forces Off-Row / LOB Allocation & I/O Overhead:** Values over `8,000` bytes (or overflowing the 8,060-byte page limit) move to `LOB_DATA` off-row pages (`TEXT_MIX`/`LOB`), causing extra random page reads.
2. **Cannot Be an Index Key Column:** SQL Server **forbids `nvarchar(max)`** in index keys (`Msg 1919` — key limit is `900` bytes clustered / `1,700` bytes non-clustered), crippling search/join performance unless using full-text search.
3. **Massive Overestimated Memory Grants (`TempDB` Spills):** SQL Server estimates average row width at **`50%` of declared size** (and assumes **`4,000+` bytes per row** for `(max)` columns!)—resulting in huge unnecessary RAM **Memory Grants** for `SORT`/`HASH` operators, stealing memory from the Buffer Pool and forcing concurrent queries to spill to `TempDB`.
4. **Disabled Features & Storage Waste:** `nvarchar` uses **2 bytes per character (UTF-16)** instead of 1 byte (`varchar` when ASCII/Latin suffices), and `(max)` prevents **In-Memory OLTP**, certain **Online operations**, and hurts Page Compression efficiency.

#### 4. Purpose of the Transaction Log (`.ldf`) & Can You Disable It?
- **Purpose:** Implements **Write-Ahead Logging (WAL)**—every data modification is written sequentially to `.ldf` *before* dirty data pages hit `.mdf`. This guarantees **ACID Atomicity & Durability**: `ROLLBACK TRANSACTION`, crash recovery (`Analysis` $\rightarrow$ `Redo` $\rightarrow$ `Undo`), Point-in-Time recovery (`BACKUP LOG ... STOPAT`), and Replication / Always On Availability Groups.
- **Can you disable the transaction log?** **No—never.** Every SQL Server database requires at least one `.ldf` file. You can minimize log retention via the **`SIMPLE` recovery model** (which auto-truncates inactive log space at checkpoints) or `BULK_LOGGED` during bulk loads, **but logging itself cannot be turned off**.

#### 5. `SELECT @@VERSION;` — What Happened to the `FROM` Clause?
- In **T-SQL** (as in PostgreSQL/MySQL), the `FROM` clause is **optional** whenever a `SELECT` evaluates scalar constants, expressions, variables, or system functions like `@@VERSION`, `GETDATE()`, or `1 + 1`. *(By contrast, Oracle historically required `SELECT ... FROM DUAL` because its parser mandated a `FROM` table reference).*

---

### Step 15.4 — Hands-On Lab A: Fast Schema-Only Clone (`AdventureWorksLT2022SchemaOnly`) & Automated Schema Verification

**Assignment Tasks:**
1. *Create a copy of `AdventureWorksLT2022` without any data, named `AdventureWorksLT2022SchemaOnly`.*
2. *The solution must execute as fast as possible.*
3. *Find a way to check if the two database schemas are exactly alike.*

#### How to do it
The fastest native T-SQL command in SQL Server is **`DBCC CLONEDATABASE`** (clones database metadata and schemas in **~1–2 seconds** without copying a single data page). Passing `WITH NO_STATISTICS, NO_QUERYSTORE` creates a clean schema-only shell, and setting `READ_WRITE` allows schema experimentation afterward *(note the Microsoft diagnostic disclaimer below regarding production use)*.

```sql
USE [master];
GO

-- Drop target if re-running the lab
IF DB_ID(N'AdventureWorksLT2022SchemaOnly') IS NOT NULL
BEGIN
    ALTER DATABASE [AdventureWorksLT2022SchemaOnly] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE [AdventureWorksLT2022SchemaOnly];
END
GO

-- 1. Create schema-only clone as fast as possible (~1.8 seconds on .\EXO)
DECLARE @t0 DATETIME2(3) = SYSDATETIME();
DBCC CLONEDATABASE (N'AdventureWorksLT2022', N'AdventureWorksLT2022SchemaOnly')
WITH NO_STATISTICS, NO_QUERYSTORE, NO_INFOMSGS;
SELECT DATEDIFF(MILLISECOND, @t0, SYSDATETIME()) AS CloneDurationMs;
GO

-- Optional: make the cloned database writable for testing (DBCC CLONEDATABASE defaults to READ_ONLY)
ALTER DATABASE [AdventureWorksLT2022SchemaOnly] SET READ_WRITE WITH NO_WAIT;
GO
```

**Verify Both Zero Data Rows and Exact Schema Equality (`Objects`, `Columns`, `Indexes`):**
```sql
-- 2. Verify physical row count in user tables is 0 (e.g., SalesLT.Customer)
SELECT COUNT_BIG(*) AS CustomerRowsInSchemaOnly
FROM [AdventureWorksLT2022SchemaOnly].SalesLT.Customer;
GO

-- 3. Automated symmetric EXCEPT check across Objects, Columns, and Indexes (all should return 0 mismatches!)
SELECT 'ObjectsDiff' AS CheckScope, COUNT(*) AS MismatchCount FROM (
    (SELECT s.name AS SchemaName, o.name AS ObjectName, o.type_desc
     FROM AdventureWorksLT2022.sys.objects o JOIN AdventureWorksLT2022.sys.schemas s ON o.schema_id = s.schema_id
     WHERE o.is_ms_shipped = 0
     EXCEPT
     SELECT s.name, o.name, o.type_desc
     FROM AdventureWorksLT2022SchemaOnly.sys.objects o JOIN AdventureWorksLT2022SchemaOnly.sys.schemas s ON o.schema_id = s.schema_id
     WHERE o.is_ms_shipped = 0)
    UNION ALL
    (SELECT s.name, o.name, o.type_desc
     FROM AdventureWorksLT2022SchemaOnly.sys.objects o JOIN AdventureWorksLT2022SchemaOnly.sys.schemas s ON o.schema_id = s.schema_id
     WHERE o.is_ms_shipped = 0
     EXCEPT
     SELECT s.name, o.name, o.type_desc
     FROM AdventureWorksLT2022.sys.objects o JOIN AdventureWorksLT2022.sys.schemas s ON o.schema_id = s.schema_id
     WHERE o.is_ms_shipped = 0)
) diff_obj;

SELECT 'ColumnsDiff' AS CheckScope, COUNT(*) AS MismatchCount FROM (
    (SELECT s.name AS SchemaName, o.name AS ObjectName, c.name AS ColumnName, tp.name AS TypeName, c.max_length, c.precision, c.scale, c.is_nullable, c.is_identity
     FROM AdventureWorksLT2022.sys.columns c
     JOIN AdventureWorksLT2022.sys.objects o ON c.object_id = o.object_id
     JOIN AdventureWorksLT2022.sys.schemas s ON o.schema_id = s.schema_id
     JOIN AdventureWorksLT2022.sys.types tp ON c.user_type_id = tp.user_type_id
     WHERE o.is_ms_shipped = 0
     EXCEPT
     SELECT s.name, o.name, c.name, tp.name, c.max_length, c.precision, c.scale, c.is_nullable, c.is_identity
     FROM AdventureWorksLT2022SchemaOnly.sys.columns c
     JOIN AdventureWorksLT2022SchemaOnly.sys.objects o ON c.object_id = o.object_id
     JOIN AdventureWorksLT2022SchemaOnly.sys.schemas s ON o.schema_id = s.schema_id
     JOIN AdventureWorksLT2022SchemaOnly.sys.types tp ON c.user_type_id = tp.user_type_id
     WHERE o.is_ms_shipped = 0)
    UNION ALL
    (SELECT s.name, o.name, c.name, tp.name, c.max_length, c.precision, c.scale, c.is_nullable, c.is_identity
     FROM AdventureWorksLT2022SchemaOnly.sys.columns c
     JOIN AdventureWorksLT2022SchemaOnly.sys.objects o ON c.object_id = o.object_id
     JOIN AdventureWorksLT2022SchemaOnly.sys.schemas s ON o.schema_id = s.schema_id
     JOIN AdventureWorksLT2022SchemaOnly.sys.types tp ON c.user_type_id = tp.user_type_id
     WHERE o.is_ms_shipped = 0
     EXCEPT
     SELECT s.name, o.name, c.name, tp.name, c.max_length, c.precision, c.scale, c.is_nullable, c.is_identity
     FROM AdventureWorksLT2022.sys.columns c
     JOIN AdventureWorksLT2022.sys.objects o ON c.object_id = o.object_id
     JOIN AdventureWorksLT2022.sys.schemas s ON o.schema_id = s.schema_id
     JOIN AdventureWorksLT2022.sys.types tp ON c.user_type_id = tp.user_type_id
     WHERE o.is_ms_shipped = 0)
) diff_col;

SELECT 'IndexesDiff' AS CheckScope, COUNT(*) AS MismatchCount FROM (
    (SELECT s.name AS SchemaName, o.name AS TableName, i.name AS IndexName, i.type_desc, i.is_unique, i.is_primary_key
     FROM AdventureWorksLT2022.sys.indexes i
     JOIN AdventureWorksLT2022.sys.objects o ON i.object_id = o.object_id
     JOIN AdventureWorksLT2022.sys.schemas s ON o.schema_id = s.schema_id
     WHERE o.is_ms_shipped = 0 AND i.name IS NOT NULL
     EXCEPT
     SELECT s.name, o.name, i.name, i.type_desc, i.is_unique, i.is_primary_key
     FROM AdventureWorksLT2022SchemaOnly.sys.indexes i
     JOIN AdventureWorksLT2022SchemaOnly.sys.objects o ON i.object_id = o.object_id
     JOIN AdventureWorksLT2022SchemaOnly.sys.schemas s ON o.schema_id = s.schema_id
     WHERE o.is_ms_shipped = 0 AND i.name IS NOT NULL)
    UNION ALL
    (SELECT s.name, o.name, i.name, i.type_desc, i.is_unique, i.is_primary_key
     FROM AdventureWorksLT2022SchemaOnly.sys.indexes i
     JOIN AdventureWorksLT2022SchemaOnly.sys.objects o ON i.object_id = o.object_id
     JOIN AdventureWorksLT2022SchemaOnly.sys.schemas s ON o.schema_id = s.schema_id
     WHERE o.is_ms_shipped = 0 AND i.name IS NOT NULL
     EXCEPT
     SELECT s.name, o.name, i.name, i.type_desc, i.is_unique, i.is_primary_key
     FROM AdventureWorksLT2022.sys.indexes i
     JOIN AdventureWorksLT2022.sys.objects o ON i.object_id = o.object_id
     JOIN AdventureWorksLT2022.sys.schemas s ON o.schema_id = s.schema_id
     WHERE o.is_ms_shipped = 0 AND i.name IS NOT NULL)
) diff_idx;
GO
```

*(Note: For a **production-supported** schema-only deployment instead of a diagnostic clone, use **DACPAC** (`SqlPackage.exe /Action:Extract` + `/Action:Publish` or SSMS **Export Data-tier Application** / **Tasks $\rightarrow$ Generate Scripts (Schema Only)**), and compare schemas using Visual Studio **Schema Compare** or `SqlPackage /Action:DeployReport`.)*

#### Key Learnings & Intentional Traps
- **Trap 1 (`sys.partitions.rows` Lies After `DBCC CLONEDATABASE`):** Even with `0` actual rows on disk, `sys.partitions.rows` inside a cloned database still shows the cloned catalog row counts (`4,280` total rows in `AdventureWorksLT2022SchemaOnly`), whereas `SELECT COUNT_BIG(*)` on user tables returns `0`! Always separate `DBCC CLONEDATABASE` and subsequent `ALTER DATABASE` / schema checks with `GO` batch boundaries.
- **Trap 2 (`DBCC CLONEDATABASE` Production Restriction):** SQL Server prints *"This database should be used for diagnostic purposes only and is not supported for use in a production environment."* Never promote a `DBCC CLONEDATABASE` shell to Production; use DACPAC or `Generate Scripts` for Prod deployments.

---

### Step 15.5 — Hands-On Lab B: Space Usage Across **All User Databases + `TempDB`** (2 Rows Each) & Shrink Pros/Cons

Part 12 ran `sys.database_files` + `FILEPROPERTY(..., 'SpaceUsed')` only inside `AdventureWorks2022`. The recap assignment asks for **all user databases plus `TempDB`**, outputting **2 rows per database** (`Data Files` and `Transaction Log`).

#### How to do it
Because `FILEPROPERTY(name, 'SpaceUsed')` requires running inside each database's own `USE [...]` context, this script iterates cleanly across all online user databases plus `tempdb`:

```sql
USE [master];
GO
SET NOCOUNT ON;

IF OBJECT_ID(N'tempdb..#SpaceReport') IS NOT NULL DROP TABLE #SpaceReport;
CREATE TABLE #SpaceReport (
    DatabaseName     SYSNAME,
    FileCategory     NVARCHAR(20),
    FileCount        INT,
    TotalAllocatedMB DECIMAL(12, 2),
    UsedSpaceMB      DECIMAL(12, 2),
    FreeSpaceMB      DECIMAL(12, 2),
    UsedPct          DECIMAL(5, 2)
);

DECLARE @db SYSNAME, @cmd NVARCHAR(MAX);
DECLARE cur CURSOR LOCAL FAST_FORWARD FOR
    SELECT name
    FROM sys.databases
    WHERE state_desc = N'ONLINE'
      AND (database_id > 4 OR name = N'tempdb')
    ORDER BY CASE WHEN name = N'tempdb' THEN 0 ELSE 1 END, name;

OPEN cur;
FETCH NEXT FROM cur INTO @db;
WHILE @@FETCH_STATUS = 0
BEGIN
    SET @cmd = N'USE ' + QUOTENAME(@db) + N';
    INSERT INTO #SpaceReport
    SELECT
        DB_NAME(),
        CASE df.[type] WHEN 0 THEN N''Data Files'' WHEN 1 THEN N''Transaction Log'' END,
        COUNT(*),
        CAST(SUM(CAST(df.size AS BIGINT)) * 8.0 / 1024.0 AS DECIMAL(12, 2)),
        CAST(SUM(CAST(FILEPROPERTY(df.name, ''SpaceUsed'') AS BIGINT)) * 8.0 / 1024.0 AS DECIMAL(12, 2)),
        CAST(SUM(CAST(df.size - FILEPROPERTY(df.name, ''SpaceUsed'') AS BIGINT)) * 8.0 / 1024.0 AS DECIMAL(12, 2)),
        CAST(SUM(CAST(FILEPROPERTY(df.name, ''SpaceUsed'') AS BIGINT)) * 100.0 / NULLIF(SUM(CAST(df.size AS BIGINT)), 0) AS DECIMAL(5, 2))
    FROM sys.database_files df
    WHERE df.[type] IN (0, 1)
    GROUP BY CASE df.[type] WHEN 0 THEN N''Data Files'' WHEN 1 THEN N''Transaction Log'' END;';

    EXEC sp_executesql @cmd;
    FETCH NEXT FROM cur INTO @db;
END
CLOSE cur;
DEALLOCATE cur;

SELECT * FROM #SpaceReport ORDER BY DatabaseName, FileCategory;
DROP TABLE #SpaceReport;
GO
```

#### Benefits & Disadvantages of Shrinking Data and Log Files
| File Type | Potential Benefit | Serious Disadvantages / Why DBAs Avoid Scheduled Shrinks |
| :--- | :--- | :--- |
| **Data Files (`.mdf` / `.ndf`)** | Reclaims large unused disk space **after a rare, permanent bulk purge** (e.g., dropping/archiving 70% of an entire database permanently). | **Causes severe index fragmentation** (`DBCC SHRINKFILE` moves tail pages backward into the first free slots in reverse order, shattering B-Tree logical order!), consumes heavy CPU/I/O/locks, bloats the transaction log, and forces slow **autogrowth stalls** the next day when data grows back. |
| **Transaction Log (`.ldf`)** | Reclaims massive bloat **after a one-time runaway transaction or missed log backup**, or fixes **excessive VLF counts** (shrink to minimal size + re-grow in fixed increments, e.g., `512 MB`/`1024 MB`). | If you shrink the `.ldf` below its normal active working set, SQL Server immediately autogrows it again—and **`.ldf` files cannot use Instant File Initialization**, forcing synchronous OS zero-initialization that stalls active transactions! |

---

### Step 15.6 — Hands-On Lab C: SQL Server 2025 Ledger Table (Record *Who* Modified Data with Maximum Security & Minimum Effort)

**Assignment Task:** *You need to record who is modifying data in a SQL Server 2025 database table. Find a solution that maximizes security while balancing easy setup with minimum effort.*

*(Also aligned with **Module 04** of Microsoft's [`sqlworkshops-sql2022workshop`](https://github.com/microsoft/sqlworkshops-sql2022workshop).)*

#### Why **Updatable Ledger Tables** Win Over Plain Triggers / CDC / Temporal Tables Alone
- A traditional DML trigger or Temporal Table records changes, **but a rogue DBA / `sysadmin` can secretly tamper with the history table or disable the trigger**.
- **SQL Server Ledger (`LEDGER = ON`)** requires **zero triggers and a single `WITH (...)` clause**, automatically captures **both** historical row versions **and** exact cryptographic **SHA-256 Merkle block hashes** (`sys.database_ledger_transactions` + `sys.database_ledger_blocks`) along with **`principal_name` (who)** and **`commit_time` (when)**—so even a `sysadmin` cannot alter historical audit entries undetected!

#### How to do it
Run this self-contained test in a sandbox database `LedgerDemoDB` (verified on `.\EXO` SQL Server 2025):

```sql
USE [master];
GO

IF DB_ID(N'LedgerDemoDB') IS NOT NULL
BEGIN
    ALTER DATABASE [LedgerDemoDB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE [LedgerDemoDB];
END
CREATE DATABASE [LedgerDemoDB];
GO
-- Snapshot Isolation is required before running sp_verify_database_ledger
ALTER DATABASE [LedgerDemoDB] SET ALLOW_SNAPSHOT_ISOLATION ON;
GO

USE [LedgerDemoDB];
GO

-- 1. Create an Updatable Ledger Table (1 clause — zero triggers needed!)
CREATE TABLE dbo.AccountBalance (
    AccountID  INT NOT NULL PRIMARY KEY,
    HolderName NVARCHAR(100) NOT NULL,
    Balance    DECIMAL(18, 2) NOT NULL
)
WITH (
    SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.AccountBalanceHistory),
    LEDGER = ON
);
GO

-- 2. Perform INSERT, UPDATE, and DELETE operations
INSERT INTO dbo.AccountBalance (AccountID, HolderName, Balance)
VALUES (1, N'Alice', 1000.00), (2, N'Bob', 500.00);

UPDATE dbo.AccountBalance SET Balance = Balance + 250.00 WHERE AccountID = 1;
DELETE FROM dbo.AccountBalance WHERE AccountID = 2;
GO

-- 3. Audit WHO modified WHAT and WHEN via the auto-generated Ledger View
SELECT
    l.AccountID,
    l.HolderName,
    l.Balance,
    l.ledger_transaction_id,
    l.ledger_operation_type_desc,
    t.commit_time,
    t.principal_name
FROM dbo.AccountBalance_Ledger l
JOIN sys.database_ledger_transactions t
    ON l.ledger_transaction_id = t.transaction_id
ORDER BY l.ledger_transaction_id, l.ledger_sequence_number;
GO

-- 4. Generate cryptographic digest & verify tamper-free integrity
DECLARE @DigestResult TABLE (database_digest NVARCHAR(MAX));
INSERT INTO @DigestResult EXEC sys.sp_generate_database_ledger_digest;

DECLARE @digest NVARCHAR(MAX) = (SELECT TOP (1) database_digest FROM @DigestResult);
SELECT @digest AS LedgerDigestJson;

EXEC sys.sp_verify_database_ledger @digests = @digest;
GO

-- 5. Optional cleanup when done inspecting
USE [master];
ALTER DATABASE [LedgerDemoDB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
DROP DATABASE [LedgerDemoDB];
GO
```

#### Key Learnings & Intentional Traps
- **Trap 1 (`sp_generate_database_ledger_digest` Signature):** `sys.sp_generate_database_ledger_digest` takes **no parameters** and outputs a single-column result set (`database_digest`), so capture it via `INSERT INTO @TableVar EXEC sys.sp_generate_database_ledger_digest;` before passing `@digest` to `sp_verify_database_ledger`.
- **Trap 2 (`Msg 37498`):** Running `sys.sp_verify_database_ledger` fails with `Msg 37498` unless **`ALLOW_SNAPSHOT_ISOLATION ON`** is enabled on the database.
- **Alternative When Auditing `SELECT` Reads Too:** Ledger records data *modifications* (`INSERT`/`UPDATE`/`DELETE`). If compliance also requires tracking **`SELECT` reads**, pair Ledger with **SQL Server Audit** (`DATABASE AUDIT SPECIFICATION` logging `SELECT, INSERT, UPDATE, DELETE` to an off-box `.sqlaudit` file).

---

## Part 16: Microsoft `sqlworkshops` (`aka.ms/sqlworkshops`) — Local SQL Server 2025 Workshop Labs

This section adapts the locally runnable modules from Microsoft Engineering's official [aka.ms/sqlworkshops](https://aka.ms/sqlworkshops) (`microsoft/sqlworkshops` $\rightarrow$ [`microsoft/sqlworkshops-sql2022workshop`](https://github.com/microsoft/sqlworkshops-sql2022workshop)) for your local **SQL Server 2025 (`.\EXO`)** instance—without requiring a paid Azure subscription, OpenShift cluster, or deprecated Big Data Clusters.

### Step 16.1 — Workshop Material Assessment (`aka.ms/sqlworkshops`)

| Workshop / Module on `aka.ms/sqlworkshops` | Can We Use It on `.\EXO`? | Verdict & Notes |
| :--- | :--- | :--- |
| **`sqlworkshops-sql2022workshop` — Module 04** (`Ledger` & Engine Scalability) | **Yes (100% Local)** | Covered directly in **Step 15.6** (SQL Server 2025 Ledger demo). |
| **`sqlworkshops-sql2022workshop` — Module 03** (`Built-in Query Intelligence` & Query Store) | **Yes (100% Local)** | Covered below in **Step 16.2** (Query Store + Memory Grant Feedback on compatibility level `170`). |
| **`sqlworkshops-sql2022workshop` — Module 06** (`New T-SQL Capabilities`) | **Yes (100% Local)** | Covered below in **Step 16.3** (`DATE_BUCKET`, `DATETRUNC`, `GREATEST`/`LEAST`, `GENERATE_SERIES`, `STRING_SPLIT` ordinal, `WINDOW`). |
| **`sqlworkshops-sql2022workshop` — Module 02** (`Azure Connected`) & **`sqlworkshops-azuresqllabs`** | **No (Cloud Paid Infra)** | Requires your own Azure subscription, Azure SQL Managed Instance, Synapse, or Arc servers (`sqlworkshops-azuresqlworkshop` link currently returns 404). |
| **`sqlworkshops-sql2022workshop` — Module 05** (`Data Virtualization / S3`) | **Optional Extra** | Requires installing the PolyBase feature + configuring an S3-compatible object store endpoint. |
| **Archived Repos** (`bdc`, `bdconopenshift`, `k8stobdc`, `sqlg2c`) | **Skip** | Deprecated / retired Big Data Clusters & Red Hat OpenShift workshops. |

---

### Step 16.2 — Module 03 Lab: Query Store & Intelligent Query Processing (`IQP_Workshop_Lab`)

In SQL Server 2022–2025, **Query Store** is enabled by default on newly created user databases (`COMPATIBILITY_LEVEL = 170` on SQL Server 2025) and powers **Intelligent Query Processing (IQP)** features such as **Memory Grant Feedback** (`persisted in Query Store!`), **CE Feedback**, and **DOP Feedback** automatically with zero application code changes.

#### How to do it
Create a skewed workload in `IQP_Workshop_Lab`, inspect captured execution metrics in **Query Store**, and observe **Memory Grant Feedback (`FEEDBACK_VALID`)** persisted inside `sys.query_store_plan_feedback`:

```sql
USE [master];
GO

IF DB_ID(N'IQP_Workshop_Lab') IS NOT NULL
BEGIN
    ALTER DATABASE [IQP_Workshop_Lab] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE [IQP_Workshop_Lab];
END
CREATE DATABASE [IQP_Workshop_Lab];
GO
ALTER DATABASE [IQP_Workshop_Lab] SET COMPATIBILITY_LEVEL = 170;
ALTER DATABASE [IQP_Workshop_Lab] SET QUERY_STORE = ON (OPERATION_MODE = READ_WRITE, QUERY_CAPTURE_MODE = ALL);
GO

USE [IQP_Workshop_Lab];
GO

-- 1. Build a skewed dataset (5 rows for RegionID=2 vs 50,000 rows for RegionID=1)
CREATE TABLE dbo.OrdersSkewed (
    OrderID  INT IDENTITY(1,1) NOT NULL PRIMARY KEY,
    RegionID INT NOT NULL,
    Amount   DECIMAL(10, 2) NOT NULL,
    Payload  CHAR(200) NOT NULL DEFAULT ('X')
);

INSERT INTO dbo.OrdersSkewed (RegionID, Amount)
SELECT 2, value * 10.0 FROM GENERATE_SERIES(1, 5);

INSERT INTO dbo.OrdersSkewed (RegionID, Amount)
SELECT 1, value * 1.5 FROM GENERATE_SERIES(1, 50000);

CREATE NONCLUSTERED INDEX IX_OrdersSkewed_RegionID
    ON dbo.OrdersSkewed (RegionID) INCLUDE (Amount);
UPDATE STATISTICS dbo.OrdersSkewed WITH FULLSCAN;
GO

CREATE OR ALTER PROCEDURE dbo.usp_GetOrdersByRegion @RegionID INT
AS
BEGIN
    SET NOCOUNT ON;
    SELECT COUNT_BIG(*) AS RowCnt, SUM(Amount) AS TotalAmt
    FROM dbo.OrdersSkewed
    WHERE RegionID = @RegionID;
END
GO

-- 2. Execute across skewed parameters to populate Query Store & IQP Feedback
EXEC dbo.usp_GetOrdersByRegion @RegionID = 2;
EXEC dbo.usp_GetOrdersByRegion @RegionID = 1;
GO 2

-- Flush in-memory Query Store buffers to disk before inspecting DMVs
EXEC sys.sp_query_store_flush_db;
GO

-- 3. Inspect captured Query Store runtime statistics
SELECT
    q.query_id,
    p.plan_id,
    rs.count_executions,
    CAST(rs.avg_duration / 1000.0 AS DECIMAL(10, 3)) AS AvgDurationMs,
    CAST(rs.avg_logical_io_reads AS DECIMAL(12, 1)) AS AvgLogicalReads,
    LEFT(qt.query_sql_text, 90) AS QuerySnippet
FROM sys.query_store_query q
JOIN sys.query_store_query_text qt ON q.query_text_id = qt.query_text_id
JOIN sys.query_store_plan p        ON q.query_id = p.query_id
JOIN sys.query_store_runtime_stats rs ON p.plan_id = rs.plan_id
WHERE qt.query_sql_text LIKE N'%OrdersSkewed%'
  AND qt.query_sql_text LIKE N'%@RegionID%'
ORDER BY rs.avg_logical_io_reads DESC;

-- 4. Inspect persisted Intelligent Query Processing (IQP) Feedback!
SELECT feature_desc, state_desc, feedback_data
FROM sys.query_store_plan_feedback;
GO

-- 5. Clean up lab database when finished
USE [master];
ALTER DATABASE [IQP_Workshop_Lab] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
DROP DATABASE [IQP_Workshop_Lab];
GO
```

#### What It Achieves
- Confirms `sys.query_store_runtime_stats` captures exact execution counts, millisecond duration, and logical reads per `query_id`/`plan_id`.
- Shows **`Memory Grant Feedback` (`FEEDBACK_VALID`)** persisted directly inside `sys.query_store_plan_feedback` (so the learned grant survives server restarts and plan cache evictions—a major upgrade introduced in SQL Server 2022 and enhanced in SQL Server 2025).
- In Production emergencies, you can also freeze a known-good execution plan using `EXEC sys.sp_query_store_force_plan @query_id = ..., @plan_id = ...;` (and undo with `sp_query_store_unforce_plan`).

---

### Step 16.3 — Module 06 Lab: Modern T-SQL Enhancements on `AdventureWorksLT2022`

These T-SQL features from **`sqlworkshops-sql2022workshop` Module 06** replace legacy multi-line workarounds (`CASE` expressions, recursive numbers CTEs, messy `DATEADD`/`DATEDIFF` math, `ISNULL` sentinel comparisons) with concise, readable native functions on **`AdventureWorksLT2022`** (compatibility level `160`+):

```sql
USE [AdventureWorksLT2022];
GO

-- 1. DATE_BUCKET + DATETRUNC: Clean weekly / monthly time-series bucketing
SELECT TOP (5)
    DATE_BUCKET(DAY, 7, OrderDate) AS WeekBucket,
    DATETRUNC(MONTH, OrderDate)    AS OrderMonth,
    COUNT(*)                       AS OrdersInBucket,
    SUM(TotalDue)                  AS BucketRevenue
FROM SalesLT.SalesOrderHeader
GROUP BY DATE_BUCKET(DAY, 7, OrderDate), DATETRUNC(MONTH, OrderDate)
ORDER BY WeekBucket;

-- 2. GREATEST / LEAST + IS DISTINCT FROM (NULL-safe comparison without COALESCE hacks)
SELECT TOP (5)
    ProductID,
    Name,
    StandardCost,
    ListPrice,
    GREATEST(StandardCost * 1.25, ListPrice * 0.90, 50.00) AS PriceFloor,
    LEAST(ListPrice, 1500.00)                              AS CappedPrice
FROM SalesLT.Product
WHERE SellEndDate IS DISTINCT FROM NULL
ORDER BY ProductID;

-- 3. STRING_SPLIT(..., 1) with position ordinal + GENERATE_SERIES (replaces Tally/Numbers CTEs)
SELECT s.value AS TagName, s.ordinal AS TagPosition
FROM STRING_SPLIT(N'SQL2025,QueryStore,Ledger,Temporal,TempDB', N',', 1) s;

SELECT value AS SlotNo
FROM GENERATE_SERIES(10, 50, 10);

-- 4. Named WINDOW clause (define window frame once, reuse across multiple aggregates)
SELECT TOP (5)
    SalesOrderID,
    CustomerID,
    TotalDue,
    SUM(TotalDue) OVER w AS Running3OrderTotal,
    AVG(TotalDue) OVER w AS Moving3OrderAvg
FROM SalesLT.SalesOrderHeader
WINDOW w AS (ORDER BY SalesOrderID ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
ORDER BY SalesOrderID;
GO
```

#### Key Learnings & Intentional Traps
- **Compatibility Level Requirement:** `GREATEST`, `LEAST`, `DATE_BUCKET`, `GENERATE_SERIES`, `IS DISTINCT FROM`, `STRING_SPLIT(..., 1)` ordinal, and named `WINDOW` clauses require database compatibility level **`160` or higher** (`AdventureWorksLT2022` and `AdventureWorks2022` already run at `160` on `.\EXO`; older restored DBs like `ERP_Demo` at `140` or `Corruption3` at `100` will reject `GENERATE_SERIES` / `GREATEST` / `WINDOW` unless upgraded or queried from a `160`/`170` context).
- **`IS [NOT] DISTINCT FROM` vs. `= NULL` / `<> NULL`:** `WHERE Col IS DISTINCT FROM @Param` treats `NULL` as comparable like any normal value (even when `ANSI_NULLS` is `ON`), eliminating verbose `(Col <> @Param OR (Col IS NULL AND @Param IS NOT NULL) OR ...)` boilerplate while remaining sargable on indexed predicates.

---

## Part 17: Automated Schema Documentation (`tbls` vs. Devart dbForge Documenter)

**Task:** Find and test a free tool that documents the structures of your user database schemas, and list features missing in that tool compared to commercial inspiration ([Devart dbForge Documenter for SQL Server sample](https://www.devart.com/samples/documenter-for-sql-server/aw/main.html)).

### Step 17.1 — Find & Test a Free Schema Documentation Tool (`tbls`)

Among free/open-source SQL Server schema documenters (**`tbls`** for Git-native Markdown + Mermaid ER diagrams, **`SchemaSpy`** for a standalone Java HTML portal + Graphviz/Viz.js diagrams, and **SSMS Database Diagrams** for basic visual FK diagrams), **`tbls`** (`k1LoW/tbls`, MIT license) is ideal here because it runs as a **single portable Windows executable** with **zero Java/Graphviz installation** and integrates cleanly into a GitHub repository.

#### How to Do It (Tested on `.\EXO` / `AdventureWorksLT2022`)
Because the local named instance `.\EXO` currently has the **SQL Server Browser service (`SQLBrowser`) disabled**, Go drivers (`go-mssqldb`) cannot resolve `.\EXO` dynamically by instance name alone—they connect directly to the instance's active TCP port (read from `sys.dm_tcp_listener_states`), using the `mssql://` DSN scheme:

> **Important:** Run this script in **Windows PowerShell / Terminal** (NOT in an SSMS T-SQL query window, which will fail with `Msg 102` / `Msg 105` syntax errors).

```powershell
# 1. Download portable tbls v1.97.0 into C:\Exo\Tools\tbls (outside the Git repo so binaries stay untracked)
$toolDir = "C:\Exo\Tools\tbls"
$docDir  = "C:\Exo\Docs\AdventureWorksLT2022"
New-Item -ItemType Directory -Force -Path $toolDir, $docDir | Out-Null

$zip = Join-Path $toolDir "tbls.zip"
Invoke-WebRequest -Uri "https://github.com/k1LoW/tbls/releases/download/v1.97.0/tbls_v1.97.0_windows_amd64.zip" -OutFile $zip
Expand-Archive -Path $zip -DestinationPath $toolDir -Force

# 2. Discover .\EXO's active IPv4 T-SQL TCP port (e.g. 49536)
$port = (sqlcmd -S ".\EXO" -E -C -h -1 -W -Q "SET NOCOUNT ON; SELECT TOP 1 port FROM sys.dm_tcp_listener_states WHERE is_ipv4 = 1 AND type_desc = 'TSQL';").Trim()
$dsn  = "mssql://127.0.0.1:${port}/AdventureWorksLT2022?trusted_connection=yes&TrustServerCertificate=true"

# 3. Generate Markdown + Mermaid ER diagrams + schema.json, then inspect documentation coverage & lint rules
$tbls = Join-Path $toolDir "tbls.exe"
& $tbls doc $dsn $docDir --er-format mermaid --force
& $tbls coverage $dsn
& $tbls lint $dsn
```

#### What It Achieves (Observed Output on `AdventureWorksLT2022`)
- Generated **`19` files** (`README.md`, `schema.json`, `14` user table `.md` files, and `3` view `.md` files) documenting all `17` tables/views, `5` stored procedures/functions (`dbo.ufnGetAllCategories`, `dbo.ufnGetCustomerInformation`, `dbo.ufnGetSalesOrderStatusText`, `dbo.uspLogError`, `dbo.uspPrintError`), and `2` triggers (`SalesLT.SalesOrderHeader` $\rightarrow$ `uSalesOrderHeader`).
- Automatically extracted **`MS_Description` extended properties** into table/column comments, generated **Mermaid `erDiagram` blocks**, extracted full **View SQL definitions** (`<details>Table Definition</details>`) and **Trigger T-SQL bodies**, and computed **`45.6%` extended-property documentation coverage** (`100%` on `BuildVersion`, `84.6%` on `ErrorLog`, down to `0%` on `SalesLT.ProductHistory` and `SalesLT.TableA`).
- Supports `tbls diff` and `tbls lint` in CI/CD pipelines to detect undocumented columns or schema drift.

---

### Step 17.2 — Features Missing in `tbls` Compared to Devart dbForge Documenter

Comparing our live `tbls v1.97.0` output on `AdventureWorksLT2022` against Devart's [dbForge Documenter AdventureWorks sample](https://www.devart.com/samples/documenter-for-sql-server/aw/main.html), the following capabilities are missing (or broken) in `tbls`:

| Category | Devart dbForge Documenter (Inspiration) | Missing / Limited in Free `tbls v1.97.0` |
| :--- | :--- | :--- |
| **Stored Procedure & Function Docs** | Dedicated pages with full parameter details, **complete T-SQL `CREATE PROCEDURE` / `CREATE FUNCTION` DDL scripts**, and dependency links. | Only lists name, type, return type, and arguments in a summary table on `README.md`—**no individual `.md` pages and no T-SQL source code** for SPs or functions. |
| **Table `CREATE TABLE` DDL Scripts** | Displays a full, syntax-highlighted `CREATE TABLE` DDL script block for every table. | Extracts SQL `def` for **views** and **triggers**, but **`def` is empty for base tables** (no `CREATE TABLE` DDL output). |
| **Output Formats & Search UI** | Exports a **self-contained interactive HTML website** with collapsible tree navigation, instant client-side search, **PDF**, and **Markdown**. | Outputs **Markdown / JSON / YAML** (+ SVG/PNG ER images) only—**no standalone searchable HTML portal and no PDF export** without adding MkDocs/Hugo + a browser PDF exporter. |
| **Inter-Object Dependency Tracking** | Full **Depends On** and **Used By** cross-reference maps across tables, views, SPs, functions, triggers, and UDTs. | Only documents **FK parent/child table links** and basic `Referenced Tables` on views (which even emitted a broken URL-encoded link `[[SalesLT].[ProductModel]](%5BSalesLT%5D.%5BProductModel%5D.md)` in `SalesLT.vProductModelCatalogDescription.md`). |
| **Security, UDTs, Schemas & Storage Metrics** | Documents **Users, Database Roles, Schemas, User-Defined Data Types (`Name`, `Phone`, `Flag`), Server/DB Properties, Filegroups**, and **table row counts / data & index space (KB/MB)**. | Completely omits **security principals, permissions, database properties, file sizing, and table row/space statistics**. |
| **GUI Add-in & Extended Property Editor** | Integrates directly into **SSMS**, includes styling templates, AI description generation, and lets you **edit `MS_Description` extended properties inline**. | Pure CLI tool—**read-only** against DB metadata and **no SSMS GUI**; writing `MS_Description` requires manual `sp_addextendedproperty` scripts. |
| **Observed `mssql` Driver Quirks (Bug)** | Clean one-row-per-column documentation with index details kept strictly in the Indexes section. | On SQL Server (`tbls v1.97.0`), columns that have index-level `MS_Description` entries appear **twice** in the Columns table and Mermaid diagram (e.g., `ProductID` duplicated in `SalesLT.Product.md`; `SalesOrderID` and `ShipDate` duplicated in `SalesLT.SalesOrderHeader.md`). |
| **Named Instance / DSN Ergonomics** | Native Windows Auth + named instance picker (`.\EXO`) out of the box. | Rejects `sqlserver://...` in `dburl` (`invalid DSN`), and fails to resolve `.\EXO` when `SQLBrowser` is disabled—requiring manual `mssql://127.0.0.1:<port>/...` lookups. |

---

## Part 18: `TSQL Easy to Advanced` — Reference Resources (`Database.Recap.Questions v1.1` Info Only)

> **Status:** Marked **Info only** by Michael (*"Included in Database.Recap.Questions v1.1"*). No mandatory deliverable is required for these links—use them as structured self-study/interview prep alongside our earlier local labs.

| Resource | Level | Focus & Recommended Use |
| :--- | :--- | :--- |
| **[SQL Easy — Interactive Online GUI](https://www.sql-easy.com/lessons/)** | **Beginner / Fundamentals** | Browser-based open-source interactive lessons covering `SELECT`, `WHERE`, `JOIN`, sorting, and basic aggregates—great for quick syntax warm-ups with zero setup. |
| **[Microsoft Learn — Write Advanced Transact-SQL Queries](https://learn.microsoft.com/en-us/training/paths/write-advanced-transact-sql-queries/)** | **Intermediate $\rightarrow$ Advanced** | Official Microsoft T-SQL modules covering subqueries, **`CROSS`/`OUTER APPLY`**, **CTEs**, **Window Functions** (`OVER`, `RANK`, `DENSE_RANK`, running totals), **`PIVOT` / `UNPIVOT` / `GROUPING SETS`**, error handling (`TRY...CATCH`, `THROW`), and dynamic SQL. |

### Practice Locally on `AdventureWorksLT2022` (Verified on `.\EXO`)
Rather than sticking only to toy browser tables, you can run Microsoft Learn's CTE + Window Function patterns directly against your local `AdventureWorksLT2022` database (building on the SQL Server 2022/2025 T-SQL enhancements already tested in **Step 16.3**):

```sql
USE [AdventureWorksLT2022];
GO

-- Example from the Advanced T-SQL path: CTE + DENSE_RANK() window function to find top-priced product(s) per category
WITH CategoryStats AS (
    SELECT
        pc.Name AS CategoryName,
        p.ProductID,
        p.Name  AS ProductName,
        p.ListPrice,
        DENSE_RANK() OVER (PARTITION BY pc.ProductCategoryID ORDER BY p.ListPrice DESC) AS PriceRank
    FROM SalesLT.Product p
    JOIN SalesLT.ProductCategory pc ON p.ProductCategoryID = pc.ProductCategoryID
)
SELECT TOP (5) CategoryName, ProductName, ListPrice, PriceRank
FROM CategoryStats
WHERE PriceRank = 1
ORDER BY ListPrice DESC;
GO
```

---

## Part 19: `Database.Recap.Questions v1.1` — Query Semantics, Engine Internals, Migration & Auditing

This section answers the six new architecture, optimizer, and T-SQL edge-case questions ahead of `Database.Recap.Questions v1.1`—each verified against **`.\EXO` (SQL Server 2025)**.

---

### Step 19.1 — Is There an Alternative to `ORDER BY` When Data Must Be Sorted?

**Question:** *"Do you have an alternative to use `ORDER BY` in a database query if the data must be sorted?"*

**Short Answer:** **Inside SQL Server, NO.** Without a top-level `ORDER BY` clause on the outer query, **result order is never guaranteed**—and SQL Server offers no query hint or setting that replaces it.

#### Why "Clever Workarounds" Fail in SQL Server
1. **Clustered Indexes do NOT guarantee output order:** SQL Server can legally scan a clustered index in **allocation order (IAM / physical page order)** instead of key order whenever `NOLOCK` is used, when **Advanced Scanning ("merry-go-round" scan)** piggybacks on another query's scan, when a **parallel scan (`CXPACKET`)** interleaves rows from multiple CPU threads, or when the optimizer picks a **nonclustered covering index** or **Hash Join / Hash Aggregate**.
2. **`TOP (100) PERCENT ... ORDER BY` inside a View / CTE / Derived Table is ignored:** A classic SQL Server myth is putting `ORDER BY` inside a view via `TOP (100) PERCENT`. As verified live on `.\EXO` (`AdventureWorksLT2022`), SQL Server's optimizer strips the sort completely unless there is a top-level `ORDER BY` on the outer `SELECT`:

```sql
USE [AdventureWorksLT2022];
GO
CREATE OR ALTER VIEW SalesLT.vTestSortedProducts AS
SELECT TOP (100) PERCENT ProductID, Name, ListPrice
FROM SalesLT.Product
ORDER BY ListPrice DESC;
GO

SET SHOWPLAN_TEXT ON;
GO
SELECT ProductID, Name, ListPrice FROM SalesLT.vTestSortedProducts;
-- Observed execution plan on .\EXO:
-- |--Clustered Index Scan(OBJECT:([AdventureWorksLT2022].[SalesLT].[Product].[PK_Product_ProductID]))
-- Notice: NO Sort operator at all! Rows return in ProductID order, NOT ListPrice DESC!
GO
SET SHOWPLAN_TEXT OFF;
GO
DROP VIEW SalesLT.vTestSortedProducts;
GO
```

#### The Only Real Alternative (Outside the Query)
- **Sort in the Application / Presentation Tier** (e.g., C# LINQ `.OrderBy()`, Power BI / SSRS sorting, frontend grid sorting). Moving sorting out of SQL Server reduces database CPU and avoids expensive **`Sort` Memory Grants** on OLTP servers—assuming the client already fetches the full unpaginated result set (for server-side **pagination** like `OFFSET ... FETCH`, SQL Server **`ORDER BY` is mandatory**).

---

### Step 19.2 — `DISTINCT` vs. `GROUP BY` to Remove Duplicates

**Question:** *"Do you prefer to use `DISTINCT` or `GROUP BY` to remove duplicates from the query result set? Please explain your answer."*

#### How SQL Server Executes Them (Verified Live on `.\EXO`)
When no aggregate functions (`COUNT`, `SUM`, `MAX`, etc.) are involved, **`DISTINCT` and `GROUP BY` are semantically identical and compile to the exact same execution plan** (`Sort (DISTINCT)` or `Hash Match (Aggregate)` / `Stream Aggregate`). Neither has an inherent speed advantage:

```sql
USE [AdventureWorksLT2022];
GO
SET SHOWPLAN_TEXT ON;
GO
SELECT DISTINCT Color FROM SalesLT.Product;
-- Plan: |--Sort(DISTINCT ORDER BY:([AdventureWorksLT2022].[SalesLT].[Product].[Color] ASC))
GO
SELECT Color FROM SalesLT.Product GROUP BY Color;
-- Plan: |--Sort(DISTINCT ORDER BY:([AdventureWorksLT2022].[SalesLT].[Product].[Color] ASC))
GO
SET SHOWPLAN_TEXT OFF;
GO
```

#### Preference & Reasoning
- **Prefer `DISTINCT`** when your **only goal is deduplicating result rows** (`SELECT DISTINCT Color ...`). It communicates **clear developer intent** to anyone reading the query, whereas `GROUP BY` without any aggregate makes reviewers look twice thinking an aggregate was forgotten.
- **Prefer `GROUP BY`** when you need **aggregates** (`COUNT(*)`, `SUM(...)`, `MIN`/`MAX`), `HAVING` filters, or `GROUPING SETS` / `ROLLUP` / `CUBE`.
- **Important Anti-Pattern Watchout:** Never use either `DISTINCT` or `GROUP BY` as a lazy Band-Aid to hide duplicate rows caused by a **missing `JOIN` predicate** (a many-to-many join explosion). In that case, fix the join or rewrite with **`EXISTS`** / a semi-join so the engine avoids scanning and sorting multiplied rows in the first place!

---

### Step 19.3 — Migrating MS SQL Server $\rightarrow$ PostgreSQL: Why Every Query Runs Slow

**Question:** *"You have migrated a database from MS SQL Server to PostgreSQL to save license costs. Now every query seems to run slow. List some reasons why?"*

1. **Stale / Missing Optimizer Statistics (`ANALYZE` not run):** After bulk-loading migrated tables into PostgreSQL, `pg_statistic` histograms are often empty or outdated until `ANALYZE` runs—causing the planner to fall back to poor row estimates and **Sequential Scans** instead of **Index Scans**.
2. **No Automatic Clustered Indexes (Heap Tables Only):** In SQL Server, Primary Keys default to **Clustered Indexes** (physically ordered B-trees, fast range scans with zero key lookups). Every PostgreSQL table is an **unordered heap** (`CLUSTER` is a one-time manual reorder, not maintained on writes), so primary-key range scans and missing **covering indexes (`INCLUDE`)** degrade into random heap I/O.
3. **MVCC Dead-Tuple Bloat & `autovacuum` Tuning:** SQL Server modifies rows in place (using `tempdb` version store only when needed), whereas PostgreSQL's MVCC writes a **new row version (tuple)** on every `UPDATE` and leaves dead tuples behind on `UPDATE`/`DELETE`. Default `autovacuum` thresholds are often too lazy for heavy OLTP tables, causing massive table/index bloat and disabling **Index-Only Scans** (which require pages to be marked all-visible in the Visibility Map by `VACUUM`).
4. **No Built-In Connection Pooling (Process-per-Connection Overhead):** SQL Server multiplexes connections onto lightweight worker threads inside one process. PostgreSQL forks a **separate OS backend process per connection**—an application migrated with hundreds of idle/active connections and no **`PgBouncer`** wastes huge amounts of RAM and CPU on context switching.
5. **Conservative Out-of-the-Box Memory Settings:** SQL Server dynamically claims memory up to `max server memory`. Fresh PostgreSQL installs default to tiny limits (e.g., `shared_buffers = 128MB`, `work_mem = 4MB`), causing sorts and hash joins to spill constantly to disk (`temp_files`).
6. **Direct T-SQL $\rightarrow$ PL/pgSQL Porting Traps & Plan Caching Differences:**
   - **Case-insensitive collations:** SQL Server defaults to case-insensitive (`CI`); naive migrations wrap columns in `LOWER(col) = ...`, which **breaks standard B-tree indexes** unless rewritten with expression indexes, `citext`, or deterministic CI ICU collations.
   - **UDFs & `#temp` tables:** Converted SQL Server scalar/table functions may lack `IMMUTABLE` / `STABLE` volatility markers (preventing index usage or inlining), and heavy `#temp` table logic in procedures behaves very differently in PL/pgSQL.
   - **Unparameterized queries / Plan Cache behavior:** SQL Server aggressively caches query plans; PostgreSQL re-plans non-prepared statements every execution and handles prepared statement custom-vs-generic plan switching (`plan_cache_mode`) differently.

---

### Step 19.4 — DBA Scenario: `MAXDOP = 1` with Zero Complaints — Keep or Increase?

**Question:** *"You are the DBA and on the first day on the job you notice that all SQL Server queries run serially (single CPU thread). The previous DBA has intentionally set `max degree of parallelism` (`MAXDOP`) to `1`. There are no user or developer complaints related to server performance. Would you leave `MAXDOP` at `1` or increase `MAXDOP`?"*

> **Relevance to `.\EXO`:** Checking your local instance right now confirms `.\EXO` itself currently runs with **`max degree of parallelism = 1`**, **`cost threshold for parallelism = 5`**, and **`8` logical CPUs across `1` NUMA node**!

#### Short Answer: **Do NOT blindly change it on Day 1—investigate first, then tune deliberately rather than leaving `1` by guesswork.**

| Why the Previous DBA May Have Set `MAXDOP = 1` (Reasons to Pause) | Why Leaving `MAXDOP = 1` Forever Can Hurt |
| :--- | :--- |
| **Vendor Mandate:** Some third-party apps explicitly require `MAXDOP = 1` at the instance level (famously **Microsoft SharePoint Server**, plus certain legacy ERP/billing platforms). | **Wasted CPU Cores & SQL Licensing:** On an 8-core (or 64-core) server, heavy analytical/reporting queries, batch ETL, `DBCC CHECKDB`, backups/compressions, and large **Index Rebuilds** are forced onto a single thread—stretching maintenance windows dramatically. |
| **High-Concurrency Micro-OLTP Workload:** Thousands of tiny sub-10ms queries running concurrently can suffer thread-pool exhaustion or severe `CXPACKET` / `CXCONSUMER` contention if cheap queries go parallel. | **Silent / Creeping Degradation:** "No complaints today" often just means users accepted slow overnight reports or nobody has run a major index rebuild during peak growth yet. |
| **Un-tuned `cost threshold for parallelism` (Default `5`):** The previous DBA may have hit CPU saturation caused by SQL Server's obsolete default threshold of `5`, and used `MAXDOP = 1` as an emergency brake. | **Database-Level Control Exists Since SQL 2016+:** Even if OLTP stays serial, individual databases or queries can use `MAXDOP` selectively instead of handicapping the whole instance. |

#### Professional DBA Playbook (What You Should Actually Do)
1. **Audit & Ask Before Touching Prod:** Check runbooks, vendor requirements, Query Store (`sys.query_store_runtime_stats`), wait stats (`CXPACKET`/`SOS_SCHEDULER_YIELD`/`THREADPOOL`), and hardware topology (`sys.dm_os_sys_info` $\rightarrow$ CPU count & NUMA nodes).
2. **If a Vendor Mandates `MAXDOP = 1` (or Benchmarks Prove OLTP Latency Worsens):** **Leave `MAXDOP = 1`** on that instance/database, and use **`OPTION (MAXDOP 4)` / `MAXDOP = 8`** specifically on maintenance jobs (`ALTER INDEX ... REBUILD WITH (MAXDOP = 4)`).
3. **If No Vendor Restriction Exists:** Test in **QA/Staging first** (or use **SQL Server 2022–2025 DOP Feedback** / Database Scoped Configuration):
   - **Raise `cost threshold for parallelism` from `5` to ~`50`** so small OLTP queries *still run serially* on 1 thread!
   - **Raise `MAXDOP` according to Microsoft's NUMA guideline** (on single-NUMA `8`-CPU systems like `.\EXO`, set `MAXDOP = 8` or `4`; on larger multi-NUMA servers, `<= 8` and `<= cores per NUMA node`) while monitoring CPU and Query Store regressions.

---

### Step 19.5 — `EXECUTE AS USER = 'TargetUser'` + `DROP` Object: What Is Logged in `ERRORLOG`?

**Question:** *"As a system administrator you can impersonate a database user, e.g. `EXECUTE AS USER = 'TargetUser';`. If you delete a database object after impersonation, what is saved in the SQL Server `ERRORLOG`? Your credentials? Or the `TargetUser` credentials?"*

> **Builds on Earlier Work:** Default Trace impersonation tracking (`LoginName` vs. `SessionLoginName` / `ORIGINAL_LOGIN()`) was already proven in [**Step 6.3 (`EXECUTE AS LOGIN = N'John'`)**](#step-63--test-databasedml-using-identity-impersonation-john) and **Part 11**. What is **new** here is verifying that (1) **`ERRORLOG` records neither account** for normal `DROP` events, and (2) database-level `EXECUTE AS USER = 'TargetUser'` (`WITHOUT LOGIN`) logs a synthetic `S-1-9-3-...` SID in `LoginName` while `SessionLoginName` still exposes your real login.

**Short Answer (Trick Question!): Neither is saved in `ERRORLOG` by default!**
Deleting a regular user database object (`DROP TABLE`, `DROP VIEW`, `DROP PROCEDURE`) is **NOT written to the SQL Server `ERRORLOG` at all** by default (unlike failed logins, server startup, `CHECKDB`, or explicit `RAISERROR ... WITH LOG`).

#### Where SQL Server *Does* Record It (Verified Live on `.\EXO`)
When we impersonated `TargetUser` and dropped `dbo.DemoDropTable` on `.\EXO`, we checked both `xp_readerrorlog` and SQL Server's **Default Trace** (`sys.fn_trace_gettable`):
- **`ERRORLOG` (`xp_readerrorlog`):** **`0` rows** for `DemoDropTable` and `TargetUser`.
- **Default Trace (`Object:Deleted` event) & SQL Server Audit (`SCHEMA_OBJECT_CHANGE_GROUP`):** SQL Server records **BOTH** identities so a sysadmin **cannot hide behind `EXECUTE AS`**:
  - **`LoginName` / `server_principal_name`:** Records the **impersonated context** (`TargetUser`—or when `TargetUser` is `WITHOUT LOGIN`, its synthetic SID `S-1-9-3-...`, matching `SUSER_SNAME()` / `SYSTEM_USER`).
  - **`SessionLoginName` / `session_server_principal_name`:** Records **YOUR true original login** (`EXOPI-908\Gustav Fausing`, matching `ORIGINAL_LOGIN()`)!
- *(If a custom DDL Trigger or audit procedure writes to `ERRORLOG` manually using `RAISERROR ... WITH LOG`, `SUSER_SNAME()` / `USER_NAME()` returns **`TargetUser`**, whereas `ORIGINAL_LOGIN()` always reveals **your true login**!)*

#### Reproducible Verification Script (Safe Self-Cleaning Test on `.\EXO`)
```sql
USE [master];
GO
IF DB_ID(N'ImpersonationTestDB') IS NOT NULL
BEGIN
    ALTER DATABASE [ImpersonationTestDB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE [ImpersonationTestDB];
END
CREATE DATABASE [ImpersonationTestDB];
GO

USE [ImpersonationTestDB];
CREATE USER [TargetUser] WITHOUT LOGIN;
CREATE TABLE dbo.DemoDropTable (ID INT PRIMARY KEY);
GRANT ALTER ON SCHEMA::dbo TO [TargetUser];

EXECUTE AS USER = 'TargetUser';
-- Inside impersonation: ORIGINAL_LOGIN() keeps your real login; USER_NAME() / SUSER_SNAME() switch
SELECT
    ORIGINAL_LOGIN() AS TrueCaller_OriginalLogin,
    SUSER_SNAME()    AS Impersonated_SuserSname,
    USER_NAME()      AS Impersonated_DbUser;
DROP TABLE dbo.DemoDropTable;
REVERT;

WAITFOR DELAY '00:00:01';

-- 1. Check ERRORLOG -> 0 rows!
EXEC master.dbo.xp_readerrorlog 0, 1, N'DemoDropTable';

-- 2. Check Default Trace -> captures BOTH impersonated LoginName (S-1-9-3-...) AND true SessionLoginName!
DECLARE @tracePath NVARCHAR(260);
SELECT @tracePath = REVERSE(SUBSTRING(REVERSE(path), CHARINDEX('\', REVERSE(path)), 260)) + N'log.trc'
FROM sys.traces WHERE is_default = 1;

SELECT TOP (5)
    t.StartTime,
    e.name AS EventName,
    t.ObjectName,
    t.LoginName        AS ImpersonatedPrincipal,
    t.SessionLoginName AS TrueOriginalLogin
FROM sys.fn_trace_gettable(@tracePath, DEFAULT) t
JOIN sys.trace_events e ON t.EventClass = e.trace_event_id
WHERE t.DatabaseName = N'ImpersonationTestDB'
  AND t.ObjectName   = N'DemoDropTable'
ORDER BY t.StartTime DESC;
GO

USE [master];
ALTER DATABASE [ImpersonationTestDB] SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
DROP DATABASE [ImpersonationTestDB];
GO
```

---

### Step 19.6 — 4-Byte `smalldatetime` + `UNION` Query Trap: Does It Return All Orders?

**Question:** *"`shipping_date` is defined as a 4-byte `smalldatetime` data type. Can you be certain that the `UNION` query below returns all orders?"*

```sql
SELECT order_id, shipping_date FROM dbo.orders WHERE shipping_date = '20261102'
UNION
SELECT order_id, shipping_date FROM dbo.orders WHERE shipping_date <> '20261102';
```

**Short Answer:** **No—you CANNOT be certain!** Without knowing the table's constraints (`shipping_date NOT NULL` and a `PRIMARY KEY`/`UNIQUE` constraint on `(order_id, shipping_date)`) **and** the transaction isolation level, this query can silently **drop or miss rows** for **three distinct relational/engine reasons**, alongside a **fourth `smalldatetime` precision/time-of-day trap**:

#### 1. `NULL` Values in `shipping_date` Vanish (Three-Valued Logic: `UNKNOWN`)
- Unshipped/pending orders commonly have `shipping_date IS NULL`.
- In SQL's three-valued logic (`TRUE`, `FALSE`, `UNKNOWN`):
  - `NULL = '20261102'` evaluates to **`UNKNOWN`**
  - `NULL <> '20261102'` also evaluates to **`UNKNOWN`**
- `WHERE` only retains rows where the predicate evaluates to **`TRUE`**, so **every `NULL` row is silently dropped from both branches**.
- *(Note: Even `SET ANSI_NULLS OFF` only changes comparisons to the literal `NULL` keyword—with a date value `'20261102'`, `NULL <> '20261102'` still drops `NULL` rows, verified below on `.\EXO`.)*

#### 2. `UNION` (Without `ALL`) Collapses Duplicate Rows
- `UNION` performs an implicit `DISTINCT` (via `Sort` or `Hash Aggregate`) across the combined output `(order_id, shipping_date)`.
- If `dbo.orders` has **no `PRIMARY KEY` or `UNIQUE` constraint** preventing duplicate `(order_id, shipping_date)` pairs (e.g., an unkeyed staging table or multi-line order table without `order_line_id`), **`UNION` silently removes valid duplicate rows** even within the same branch.

#### 3. Concurrency Anomaly Under `READ COMMITTED` (Two Separate Table Scans)
- Because `UNION` executes **two separate queries/scans** against `dbo.orders` sequentially, under SQL Server's default locking **`READ COMMITTED`** isolation level (when `READ_COMMITTED_SNAPSHOT` is `OFF`), shared locks are released as each scan moves on.
- If another transaction **updates** an order's `shipping_date` from `'2026-11-03'` $\rightarrow$ `'2026-11-02'` *after* Branch 1 has already passed that row and *before* Branch 2 reaches it, **Branch 1 never sees it and Branch 2 skips it (`<>` is false)**—so the row disappears completely from the result! *(Under `RCSI` / `SNAPSHOT` / `REPEATABLE READ` / `SERIALIZABLE`, or in a single scan, this window cannot happen.)*

#### 4. Why the Question Mentions "4-Byte `smalldatetime`" (Time Precision, Rounding & Distractor)
- **What `smalldatetime` actually stores:** `4 bytes` total = **`2 bytes`** for days since `1900-01-01` + **`2 bytes`** for minutes since midnight (`1900-01-01 00:00` through `2079-06-06 23:59`, **1-minute granularity**, rounding seconds `>= :30` **up** to the next minute).
- **Time-of-day business logic trap:** `'20261102'` implicitly converts to **`2026-11-02 00:00:00`**. Any order shipped later that same day (e.g., `'2026-11-02 14:30'`) fails `=` and falls into the `<>` branch instead. For non-`NULL` rows that doesn't drop them by itself, **but** it breaks any developer assumption that Branch 1 captures *"all orders on Nov 2"*.
- **Midnight rounding edge case:** Because `smalldatetime` rounds `>= :30` seconds up, a row inserted as `'2026-11-01 23:59:30'` is physically stored as **`2026-11-02 00:00:00`** and unexpectedly matches Branch 1!
- **Format safety note (Why `'20261102'` has no separator):** Unseparated `YYYYMMDD` (`'20261102'`) is always interpreted safely regardless of `SET DATEFORMAT` / login language. By contrast, hyphenated `'2026-11-02'` on `smalldatetime`/`datetime` flips to **`February 11, 2026`** under `SET DATEFORMAT dmy` (Danish/UK settings)—verified below on `.\EXO`! *(In this query `'20261102'` is written safely, making `smalldatetime` partly an interview distractor from the `NULL`/`UNION`/locking issues.)*

#### Summary: When Could It Ever Be Certain?
Only if **all three** hold simultaneously:
1. `shipping_date` has a **`NOT NULL`** constraint,
2. `order_id` (or `(order_id, shipping_date)`) has a **`PRIMARY KEY` / `UNIQUE`** constraint, **and**
3. It executes under a **snapshot/repeatable-consistent isolation level** (`READ_COMMITTED_SNAPSHOT ON`, `SNAPSHOT`, `REPEATABLE READ`, or `SERIALIZABLE`).

#### Live Verification on `.\EXO`
```sql
SET NOCOUNT ON;
DECLARE @orders TABLE (order_id INT NOT NULL, shipping_date SMALLDATETIME NULL);
INSERT INTO @orders VALUES
  (1, '2026-11-02 00:00'),
  (2, '2026-11-02 14:30'),
  (3, '2026-11-03 09:00'),
  (4, NULL),
  (1, '2026-11-02 00:00'),     -- duplicate row without PK
  (5, '2026-11-01 23:59:30');  -- rounds UP to 2026-11-02 00:00!

-- Actual rows = 6, but UNION query returns only 4 (drops NULL Order 4 AND collapses duplicate Order 1!)
SELECT 'ActualRowCount' AS CheckName, COUNT(*) AS Cnt FROM @orders
UNION ALL
SELECT 'UnionQueryCount', COUNT(*) FROM (
    SELECT order_id, shipping_date FROM @orders WHERE shipping_date = '20261102'
    UNION
    SELECT order_id, shipping_date FROM @orders WHERE shipping_date <> '20261102'
) q;

-- Even SET ANSI_NULLS OFF still drops NULL against a date literal (returns 5 of 6 under UNION ALL)
SET ANSI_NULLS OFF;
SELECT 'AnsiNullsOffCount' AS CheckName, COUNT(*) AS Cnt FROM (
    SELECT order_id, shipping_date FROM @orders WHERE shipping_date = '20261102'
    UNION ALL
    SELECT order_id, shipping_date FROM @orders WHERE shipping_date <> '20261102'
) q2;
SET ANSI_NULLS ON;

-- DATEFORMAT dmy trap check: '20261102' stays Nov 2, whereas '2026-11-02' flips to Feb 11!
SET DATEFORMAT dmy;
SELECT CAST('20261102' AS SMALLDATETIME) AS UnseparatedISO,
       CAST('2026-11-02' AS SMALLDATETIME) AS HyphenatedDMY_Trap;
SET DATEFORMAT mdy;

-- Safe single-scan alternative (never drops NULLs, never collapses rows, captures all of Nov 2!)
SELECT order_id, shipping_date,
       CASE
           WHEN shipping_date >= '20261102' AND shipping_date < '20261103' THEN 'Shipped_2026_11_02'
           WHEN shipping_date IS NULL THEN 'Not_Shipped_Yet'
           ELSE 'Other_Date'
       END AS SafeCategory
FROM @orders
ORDER BY order_id;
```
- **Observed Results on `.\EXO`:**
  - `ActualRowCount = 6`, `UnionQueryCount = 4` (Order `4` with `NULL` lost + duplicate Order `1` collapsed).
  - `AnsiNullsOffCount = 5` (even with `ANSI_NULLS OFF` and `UNION ALL`, `NULL` Order `4` is still lost).
  - `Order 5` (`'2026-11-01 23:59:30'`) stored and returned as **`2026-11-02 00:00:00`**.
  - Under `SET DATEFORMAT dmy`: `UnseparatedISO = 2026-11-02 00:00:00`, `HyphenatedDMY_Trap = 2026-02-11 00:00:00`.
- **Best Practice Fix:** Never split one table into two `UNION` scans for a complement filter—read the table **once** (`SELECT order_id, shipping_date FROM dbo.orders;`), use a **half-open range** (`>= '20261102' AND < '20261103'`) if classifying full calendar days, or use **`UNION ALL`** + **`IS DISTINCT FROM`** (SQL Server 2022–2025, from **Step 16.3**) if two branches are strictly required.




