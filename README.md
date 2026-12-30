# Driving licence management

I built this C# Windows Forms application with my mentor as a learning project. It follows a driving licence application from the first test appointment to licence issuance.

**Windows Forms · .NET Framework 4.8 · ADO.NET · SQL Server**

[Project requirements](DVLD%20-%20Project%201%20-%20Requirements%20v1.docx.pdf) · [Database diagram](DVLD%20Database.png)

## Example workflow

1. Find or create a person and start a licence application.
2. Schedule the vision, written and road tests.
3. Issue a licence after the required tests are passed.
4. Review the driver record when processing a renewal, replacement or release of a detained licence.

The application also supports international licences and multiple vehicle classes. The [local application class](DVLD_Buisness/clsLocalDrivingLicenseApplication.cs) checks previous test results and whether an active appointment already exists.

<details>
<summary>Database design</summary>

![Database design for driving licence applications](DVLD%20Database.png)

</details>

## Project structure

| Directory | Responsibility |
| --- | --- |
| [DVLD](DVLD) | Desktop forms and Visual Studio solution |
| [DVLD_Buisness](DVLD_Buisness) | Application, test, driver and licence logic |
| [DVLD_DataAccess](DVLD_DataAccess) | Data access and connection settings |

## Project Overview
https://bit.ly/csDVLD

## Run locally

1. On Windows, install Visual Studio with .NET desktop development, the .NET Framework 4.8 targeting pack and SQL Server.
2. Restore `DVLD.bak` from the [database folder](Database) to an isolated local SQL Server instance.
3. Set the local database connection in `DVLD_DataAccess/clsDataAccessSettings.cs`. Keep credentials out of commits.
4. Open [DVLD.sln](DVLD/DVLD.sln), select the Windows Forms project as the startup project, then build and run.
5. Use a test account from your local database to try the workflow.

### Login Details:
- **Username**: `test`
- **Password**: `0000`
