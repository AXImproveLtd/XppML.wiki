# Technology
XppML has been written in pure X++, without .net code or external dll's.

It uses a separate MSSQL database to store the X++ source converted to XML, as Dynamics AX does not support XML columns.

# Installation

The sequence of actions
1. Create the database, table and xml index
2. Assign rights to the newly created database
3. Load the labels
4. Import the XPO
5. Configure 
6. Synchronise the view

## Create the database, table and xml index. 
Below is the script you can use to create the necessary objects.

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

CREATE PRIMARY XML INDEX [SOURCE_IDX] ON [XppML].[dbo].[MARKUP] ( [SOURCE] )
WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON)
GO
```

The script is also quoted in `\Classes\XppMLSourceMarkup\createSQLDatabaseAndTable`


## Assign rights to the newly created database

The AOS will need to access the table in the database. 
As it is not advised to run AOS with high privileges you will probably need explicitly grant the AOS's AD user appropriate rights. 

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
> Replace the '\<AOS AD account\>' with the AD name of the account AOS is using.  It should be in form **domain**\\**user**

## Load the labels

Rename the file _PMLen-us.ald_ to match your language, and navigate in the AOT to `\Label files`. Use **Load from file** to import the labels.

## Import the XPO 

Use the layer and model of your choice. 
The initial DB Sync will reveal problems with `XppMLMarkup` view. This is expected, and the next steps address the problem.

## Configure

Open the Parameters form. It should show that XppML documents are stored in XppML.dbo.MARKUP table and that the Test run is limited to 10 rows. 

> No changes needed if you have followed the script. 

## Synchronise the view

Open the AOT `\Data Dictionary\Views\XppMLMarkup` and do Synchronize action. 

You should be able to run the table browser on the view to verify it has two custom columns: `Path` and `Source` but no data.

> Although the `Source` column is present in the output, due to an AX bug it does not show in AOT. 
