# Note: This project is not yet secured for production use

tasktServer is a .NET Core Application, using React for UI Rendering and SQL Server for data storage.  This guide assumes some level of technical knowledge and is a work in progress.  We will be creating a new IIS site and then deploying the application manually.

## 1) Download and Install Pre-requisites

Download Latest tasktServer Alpha Binaries
- https://github.com/saucepleez/tasktServer/releases/download/0.0.0.3/tasktServerBinaries.zip or build from source

Download and install SQL Server 2017
- https://www.microsoft.com/en-us/download/confirmation.aspx?id=55994

Download and install SQL Server Management Studio (SSMS)
- https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017

Download and install .NET Core 2.2 Windows Hosting Bundle
- https://dotnet.microsoft.com/download/thank-you/dotnet-runtime-2.2.3-windows-hosting-bundle-installer

## 2) Create Website in IIS
- Open Server Manager > Open IIS > Right-Click "Sites" > Select "Add Website"
![](https://i.imgur.com/g8mTgmy.png)
- Press "OK" to create the site

## 3) Copy Files to Website Folder and Add Permissions

Copy tasktServer Files to Folder Indicated in 'Add Website" Step
  - Right Click Server Name and Select 'Explore'
  - Copy tasktServer Alpha Binaries Files to Folder
![](https://i.imgur.com/wHbwqRU.png)
  - Confirm Permissions on Parent Folder for IIS_IUSRS - if it is missing then create it with indicated permissions.

![](https://i.imgur.com/blKMnQQ.png)

## 4) Update SQL Server Configurations (If not created)
- Enable SQL Server Authentication (https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/change-server-authentication-mode?view=sql-server-2017)
- Create SQL User (https://docs.microsoft.com/en-us/sql/relational-databases/security/authentication-access/create-a-database-user?view=sql-server-2017)

- Example:
    CREATE LOGIN tasktApp WITH PASSWORD = 'pass@123';
    CREATE USER tasktApp FOR LOGIN tasktApp;  

- Right-Click 'DatabaseName' > Properties > Permissions > Grant roles to ID
- Confirm TCP Remote Access is enabled

## 5) Execute Database SQL Script
See https://github.com/saucepleez/tasktServer/blob/master/Scripts/taskt-db.sql to create the required tables

## 6) Update Connection String in `appsettings.json`
    {
       "Logging": {
        "LogLevel": {
          "Default": "Warning"
        }
      },
      "AllowedHosts": "*",
      "ConnectionString": "Server=LOCALHOST\\SQLEXPRESS;Database=taskt;User Id=tasktApp;Password=pass@123;"
    }

After this has been completed, you should now have a running copy of tasktServer!

![](https://i.imgur.com/5S7j5Ty.png)