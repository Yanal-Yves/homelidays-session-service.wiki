# System Requirements
To use Homelidays Session Service in your web app:
* Internet Information Services 7.5 or higher on 32 bits or 64 bits Windows operating system
* Sql Server 2005 or later

# Download setup

Choosing between 32 bits vs 64 bits of Homelidays Sessions Service depends on the IIS application pool (w3wp.exe) being 32 or 64 bits. Check the "Enable 32-bit applications" option of the IIS application pool :

*   If your application pool is running inside a 32 bits process (i.e "Enable 32-bit applications" is set to true), you should install the 32 bit version of Homelidays Session Service.
*   If your application pool is running inside a 64 bits process (i.e "Enable 32-bit applications" is set to false), you should install the 64bit version of Homelidays Session Service.

Depending if you are targeting a 32 bits or a 64 bits application pool, download [the last Homelidays Session Service release](../releases).
# Install the setup by following the wizard

The Homelidays Session Service installer needs to be installed on every web server where it needs to run.

The Session Service installer will:

1. Install the prerequisites:
   * Microsoft Visual C++ runtime libraries if needed
   * .Net Framework 3.5 if needed
2. Create a folder in C:\Program Files\Homelidays and copy its files in it
3. Register the COM component for Classic ASP in the registry
4. Install .NET Library in the Global Assembly Cache (GAC)

Double click on the **setup.exe** (not the setup.msi file!) file and follow the wizard.
If needed setup.exe will install the prerequisites while setup.msi won't. 
Once this prerequisites installed, you should go through the following:

[[Install-the-Homelidays-Session-Service_1.png|alt=Homelidays Session Service Installation step 1]]

[[Install-the-Homelidays-Session-Service_2.png|alt=Homelidays Session Service Installation step 2]]

[[Install-the-Homelidays-Session-Service_3.png|alt=Homelidays Session Service Installation step 3]]

[[Install-the-Homelidays-Session-Service_4.png|alt=Homelidays Session Service Installation step 4]]

[[Install-the-Homelidays-Session-Service_5.png|alt=Homelidays Session Service Installation step 5]]

# `[dbo].[Session]` table creation
To create the `[dbo].[Session]` table you have two options:
1. Session Service can created the table automatically so the database user should have the right to execute the `CREATE TABLE` statement. This is convenient for developing purpose but often database engineers don't allow applications to create tables.
2. You can create the table yourself and don't give any `CREATE TABLE` right (this was the option chosen at Homelidays). [Here you can get the create table script](../blob/master/AspSessionService/Createtables.sql)

# Change the connection string

## For ASP configure the ADO connection string

Open the `C:\Program Files\Homelidays\Session Service\AspSessionServiceConfig.xml` file and edit the connection string.

The file should looks like:

``` XML
<?xml version="1.0"?> 
<Partitions> 
    <Partition> 
        <ConnectionString>Provider=SQLOLEDB.1;Data Source=.\;Initial Catalog=tempdb;</ConnectionString> 
        <Login>sa</Login> 
        <Password>123456</Password> 
    </Partition> 
</Partitions>
```

Integrated security has not been tested yet so I don't know if it works.

## For ASP.NET configure the ADO.NET connection string

In the installation folder (`C:\Program Files\Homelidays\Session Service`), edit the `AspSessionServiceConfigAdo.Net.xml` and configure your connection string.

The file should looks like:
``` XML
<?xml version="1.0"?> 
<Partitions> 
    <Partition> 
        <ConnectionString>Data Source=.\;Initial Catalog=tempdb;</ConnectionString> 
        <Login>sa</Login> 
        <Password>123456</Password> 
    </Partition> 
 </Partitions>
```
Integrated security has not been tested yet so I don't know if it works.

# Install the SQL job that clears expired session

A SQL job should be install to clear expired session every minute.

Open the `C:\Program Files\Homelidays\Session Service\01 Job.sql` file and set:

1.  The job owner name (@owner_login_name);
2.  The database name (@database_name).

Run the script to install the job.

Make sure the Sql Agent is started and ensure it's configured to automatically start at boot time ;-).

# Add some more rights as long as issue [#1](../../issues/1) is not resolved

The installation folder needs some more writes so that the Session Service COM component (used for Classic ASP) can write its logs.

The account that runs the Classic ASP application pool needs to have write access to the Session Service installation folder either :

* C:\Program Files\Homelidays\Session Service
* C:\Program Files\Homelidays\Session Service x64

# IISReset

You may need to perform an IISReset before using the Homelidays Session Service.

[Use the Session Service in classic ASP code](Use-the-Session-Service-in-classic-ASP-code)

[Use the Session Service in ASP.NET code](Use-the-Session-Service-in-ASP.NET-code)