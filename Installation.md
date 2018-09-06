# Technology
XppML has been written in pure X++, without .net code or external dll's, and uses separate MSSQL database to store the X++ source converted to XML.

The sequence of actions
1. Create the database
2. Assign rights to the newly created database
3. Import the xpo.


# Installation
## Create the database. 
```sql
CREATE DATABASE [XppML]
 CONTAINMENT = NONE
 ON  PRIMARY
( NAME = N'XppML', FILENAME = N'XppML.mdf' , SIZE = 10240KB , MAXSIZE = UNLIMITED, FILEGROWTH = 10240KB )
 LOG ON
( NAME = N'XppML_log', FILENAME = N'XppML.ldf' , SIZE = 10240KB , MAXSIZE = 1048576KB , FILEGROWTH = 10240KB )
GO

ALTER DATABASE [XppML] SET RECOVERY SIMPLE
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [XppML].[dbo].[MARKUP](
    [SOURCE] [xml] NOT NULL,
    [XREFPATHSREF] [bigint] NOT NULL,
 CONSTRAINT [XppML_XREFPATHSREF_IDX] PRIMARY KEY CLUSTERED
(
    [XREFPATHSREF] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]

GO

ALTER TABLE [XppML].[dbo].[MARKUP]  WITH CHECK ADD CHECK  (([XREFPATHSREF]<>(0)))
GO
```

The script is also contained in `\Classes\XppMLSourceMarkup\createSQLDatabaseAndTable`


## Assign rights to the newly created database
> replace the '<AOS AD account>' with the AD name of the account AOS is using.  It should be in form **domain**\**user**

```sql
USE [XppML]
GO
CREATE USER [<AOS AD account>] FOR LOGIN [<AOS AD account>]
GO
ALTER ROLE [db_datareader] ADD MEMBER [<AOS AD account>]
GO
ALTER ROLE [db_datawriter] ADD MEMBER [<AOS AD account>]
GO
```

## Import the xpo file. 
> The initial DB Sync will reveal problems with `XppMLMarkup` view. This is normal.

## Configure XppML.

Open the Parameters form. It should show that XppML documents are stored in XppML.dbo.MARKUP table and Test run is limited to 10 rows. No changes needed if you followed the script. 