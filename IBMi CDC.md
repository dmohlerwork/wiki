
# Design

# Guides

## Add New File

Populate SCHEMAHIST for new file:
```
INSERT INTO @CDCJRN.SCHEMAHIST
(
START_TIMESTAMP,
START_GLOBAL_SEQUENCE,
END_TIMESTAMP,
END_GLOBAL_SEQUENCE,
VARIANT,
TABLENAME,
JSON_SCHEMA
)
VALUES
(
current timestamp,
0,
'9999-12-31 00:00:00',
9999999999999999999999999,
'TEST1',
'SAFILEP',
(
SELECT JSON_ARRAYAGG(
JSON_OBJECT(
'ORDINAL_POSITION' : ORDINAL_POSITION,
'COLUMN_NAME' : COLUMN_NAME,
'DATA_TYPE' : DATA_TYPE,
'LENGTH' : LENGTH,
'NUMERIC_SCALE' : IFNULL(NUMERIC_SCALE, 0),
'STORAGE' : STORAGE,
'CCSID' : IFNULL(CCSID, 0),
'COLUMN_HEADING' : VARCHAR(COLUMN_HEADING)
)
ORDER BY ORDINAL_POSITION
) AS DOC
FROM QSYS2.SYSCOLUMNS
WHERE TABLE_NAME = 'SAFILEP'
AND TABLE_SCHEMA = '@DPS60F'
LIMIT 1
)
);
```

Add new record for file to CDCFILEP.  
Wait for the streaming delay time to ensure that all changes are captured. Time delay can be found in `CDCPARAMP.PCSTRDELAY`.

Run initial load program for the new file.

## Add New Variant

# File Source

## CDCFILEP Capture File

```
      **********************************************************************************************
      **                                                                                          **
      ** CDCFILEP - CDC Capture File (CF)                                                         **
      **            Controls which files are ingested for CDC under each variant                  **
      **                                                                                          **
      **********************************************************************************************
      **                                                                                          **
      **********************************************************************************************
      ** MODIFICATION DESCRIPTION                                                                 **
      **                                                                                          **
      ** MOD NUMBER ¦ PROGRAMMER ¦ DATE       ¦ DESCRIPTION                                       **
      **------------¦------------¦------------¦-------------------------------------------------- **
      ** J420       ¦ DAM        ¦ 04/24/2026 ¦ Created                                           **
      **            ¦            ¦            ¦                                                   **
      **********************************************************************************************
      *
     A          R CDCFILEF1                 TEXT('CDC Capture File')

     A            CFVARIANT     15A         TEXT('CDC Variant Name')
     A            CFFILE        10A         TEXT('File Name')
      * Keys
     A          K CFVARIANT
      * 
```

## CDCFILEL1 Capture File Ordered by File
This file is no longer strictly needed.
```
      **********************************************************************************************
      **                                                                                          **
      ** CDCFILEL1 - CDC Capture File By File Logical (CF)                                        **
      **             Used for file uniqueness constraint                                          **
      **                                                                                          **
      **********************************************************************************************
      **                                                                                          **
      **********************************************************************************************
      ** MODIFICATION DESCRIPTION                                                                 **
      **                                                                                          **
      ** MOD NUMBER ¦ PROGRAMMER ¦ DATE       ¦ DESCRIPTION                                       **
      **------------¦------------¦------------¦-------------------------------------------------- **
      ** J420       ¦ DAM        ¦ 06/30/2026 ¦ Created                                           **
      **            ¦            ¦            ¦                                                   **
      **********************************************************************************************
      *
     A          R CDCFILEF1                 PFILE(CDCFILEP)
     A                                      TEXT('CDC Capture File By File -
     A                                      Logical')
      * Keys
     A          K CFFILE
      * 
```

## CDCLCKP Lock File
```
      **********************************************************************************************
      **                                                                                          **
      ** CDCLCKP - CDC Job Lock File (JL)                                                         **
      **           Prevents duplicate jobs in CDC process                                         **
      **                                                                                          **
      **********************************************************************************************
      **                                                                                          **
      **********************************************************************************************
      ** MODIFICATION DESCRIPTION                                                                 **
      **                                                                                          **
      ** MOD NUMBER ¦ PROGRAMMER ¦ DATE       ¦ DESCRIPTION                                       **
      **------------¦------------¦------------¦-------------------------------------------------- **
      ** J420       ¦ DAM        ¦ 04/24/2026 ¦ Created                                           **
      **            ¦            ¦            ¦                                                   **
      **********************************************************************************************
      *
     A          R CDCLCKF1                  TEXT('CDC Job Lock File')

     A            JLVARIANT     15A         TEXT('CDC Variant Name')
     A            JLJOB         10A         TEXT('Job Name')
      * Keys
     A          K JLVARIANT
     A          K JLJOB
      * 
```

## CDCLOGP Log File

```
      **********************************************************************************************
      **                                                                                          **
      ** CDCLOGP - CDC Log File (CL)                                                              **
      **           Log job and IFS files for debugging                                           **
      **                                                                                          **
      **********************************************************************************************
      **                                                                                          **
      **********************************************************************************************
      ** MODIFICATION DESCRIPTION                                                                 **
      **                                                                                          **
      ** MOD NUMBER ¦ PROGRAMMER ¦ DATE       ¦ DESCRIPTION                                       **
      **------------¦------------¦------------¦-------------------------------------------------- **
      ** J420       ¦ DAM        ¦ 04/27/2026 ¦ Created                                           **
      **            ¦            ¦            ¦                                                   **
      **********************************************************************************************
      *
     A          R CDCLOGF1                  TEXT('CDC Log File')

     A            CLVARIANT     15A         TEXT('CDC Variant Name')
      * Submitting job information
     A            CLSBMJOB      10A         TEXT('Submiting Job Name')
     A            CLSBMUSER     10A         TEXT('Submitting Job User')
     A            CLSBMNUM       6P 0       TEXT('Submitting Job Number')
     A            CLSBMPGM      10A         TEXT('Submitting Program')
      * Log job information
     A            CLLOGJOB      10A         TEXT('Log Job Name')
     A            CLLOGUSER     10A         TEXT('Log Job User')
     A            CLLOGNUM       6P 0       TEXT('Log Job Number')
     A            CLLOGPGM      10A         TEXT('Logging Program Name')
      * Log data
     A            CLENTRY         Z         TEXT('Entry Timestamp')
     A            CLNOTES      500A         TEXT('Log Text')
      * IFS file data
     A            CLFILE        50A         TEXT('File being Decoded')
     A            CLFRECORDS    15P 0       TEXT('Records in IFS File')
     A            CLFJRNSTRT      Z         TEXT('First Record Journal Time')
     A            CLFJRNEND       Z         TEXT('Last Record Journal Time')
     A            CLFSIZE       15P 0       TEXT('IFS Size Estimate (Bytes)')
      * Keys
     A          K CLVARIANT
     A          K CLENTRY                   DESCEND
      * 
```

## CDCPARAMP CDC Parameter File
```
      **********************************************************************************************
      **                                                                                          **
      ** CDCPARAMP - CDC Parameter File (PC)                                                      **
      **             Configurable options for CDC by variant                                      **
      **                                                                                          **
      **********************************************************************************************
      **                                                                                          **
      **********************************************************************************************
      ** MODIFICATION DESCRIPTION                                                                 **
      **                                                                                          **
      ** MOD NUMBER ¦ PROGRAMMER ¦ DATE       ¦ DESCRIPTION                                       **
      **------------¦------------¦------------¦-------------------------------------------------- **
      ** J420       ¦ DAM        ¦ 04/24/2026 ¦ Created                                           **
      **            ¦            ¦            ¦                                                   **
      **********************************************************************************************
      *
     A          R CDCPARAMF1                TEXT('CDC Parameter File')

     A            PCVARIANT     15A         TEXT('CDC Variant Name')
     A            PCJRNLIB      10A         TEXT('Journal Library')
     A            PCJRNNAME     10A         TEXT('Journal Name')
     A            PCSTRDELAY     5P 0       TEXT('Stream Delay')                Repeat (Seconds)
     A            PCDECDELAY     5P 0       TEXT('Decoder Delay')               File Age (Minutes)
     A            PCSTRRETRY     3P 0       TEXT('Streaming Retries')           Stream Query retries
     A            PCDECRETRY     3P 0       TEXT('Decoder Retries')             Decode Query retries
     A            PCDECJOB       3P 0       TEXT('Maximum Decoder Jobs')        Concurrent decoder job
     A            PCSEQPRE       4P 0       TEXT('Sequence Prefix Number')      Uniqueness prefix
     A            PCLASTSEQ     21P 0       TEXT('Sequence Number')             Last retrieved
     A            PCENABLED      1A         TEXT('CDC Enabled (Y-Yes or N-No)') Graceful shutdown
      * Keys
     A          K PCVARIANT
      * 
```

# SQL Table Source

## `<variant name>` Journal Streaming Table
Must be created for each variant.  

Create Table:
```
CREATE TABLE <@CDCJRN/CDCJRN>.<variant name>
(
JDD_ID Decimal(25, 0) NOT NULL,
JD_ENTRY_TIMESTAMP Timestamp (6) NOT NULL,
-- 4 digit prefix added for uniqueness
JD_SEQUENCE_NUMBER Decimal(21, 0) NOT NULL,
JD_JOURNAL_CODE Character(1) NOT NULL,
JD_JOURNAL_ENTRY_TYPE Character(2) NOT NULL,
JDD_JOURNAL_MEANING Varchar(50) NOT NULL,
JD_COUNT_OR_RRN Bigint NOT NULL,
JD_ENTRY_DATA Blob(2G) NOT NULL,
JD_OBJECT Varchar(30) NOT NULL,
JDD_FILE_LIBRARY Varchar(10) NOT NULL,
JDD_FILE_NAME Varchar(10) NOT NULL,
JDD_FILE_MEMBER Varchar(10) NOT NULL,
JD_CURRENT_USER Varchar(10) NOT NULL,
JD_JOB_NAME Varchar(10) NOT NULL,
JD_JOB_USER Varchar(10) NOT NULL,
JD_JOB_NUMBER Varchar(6) NOT NULL,
JD_PROGRAM_NAME Varchar (10) NOT NULL,
PRIMARY KEY(JDD_ID)     
);
```

Enable Journalling:
```
STRJRNPF FILE(<@CDCJRN/CDCJRN>/<variant name>) JRN(@JRNLIB/OMSJRN) IMAGES(*AFTER) OMTJRNE(*OPNCLO)
```

Create Labels:
```
LABEL ON <@CDCJRN/CDCJRN>.<variant name>
(
--                          ....+....1....+....2....+....3....+....4....+....5....+....6
JDD_ID IS                  'Global              Journal Entry       Sequence Number',
JD_ENTRY_TIMESTAMP IS      'Timestamp           Record Added        To Journal',
JD_SEQUENCE_NUMBER IS      'Journal Entry       Sequence Number',
JD_JOURNAL_CODE IS         'Journal Entry       Category',
JD_JOURNAL_ENTRY_TYPE IS   'Journal Entry       Type',
JDD_JOURNAL_MEANING IS     'Journal Entry       Operation           Description',
JD_COUNT_OR_RRN IS         'File Record         Identifier (RRN)',
JD_ENTRY_DATA IS           'Unprocessed         Journal Entry Data',
JD_OBJECT IS               'Changed Record      Full Object Name',
JDD_FILE_LIBRARY IS        'Changed Record      File Library',
JDD_FILE_NAME IS           'Changed Record      File Name',
JDD_FILE_MEMBER IS         'Changed Record      File Member',
JD_CURRENT_USER IS         'Changed Record      Current Job User',
JD_JOB_NAME IS             'Changed By          Job Name',
JD_JOB_USER IS             'Changed By          Start Job User',
JD_JOB_NUMBER IS           'Changed By          Job Number',
JD_PROGRAM_NAME IS         'Changed By          Program Name'
--                          ....+....1....+....2....+....3....+....4....+....5....+....6   
);
```

Create Index:  
Used to increase performance of decoder queries.
```
CREATE INDEX <@CDCJRN/CDCJRN>.<variant name>_DECODER_FILE_LOOKUP
    ON (@CDCJRN or CDCJRN).<variant name> (TABLENAME);
```

## SCHEMAHIST Schema History Table
Create table:  
```
CREATE TABLE <@CDCJRN/CDCJRN>.SCHEMAHIST
(
ID BIGINT NOT NULL
GENERATED ALWAYS AS IDENTITY,
START_TIMESTAMP TIMESTAMP(6) NOT NULL,
START_GLOBAL_SEQUENCE DECIMAL(25,0) NOT NULL, 
END_TIMESTAMP TIMESTAMP(6) NOT NULL,
END_GLOBAL_SEQUENCE DECIMAL(25,0) NOT NULL,
VARIANT VARCHAR(15),
TABLENAME VARCHAR(10), 
JSON_SCHEMA CLOB(1000000),
PRIMARY KEY (ID)
);
```

Enable Journalling:
```
STRJRNPF FILE(<@CDCJRN/CDCJRN>/SCHEMAHIST) JRN(@JRNLIB/OMSJRN) IMAGES(*AFTER) OMTJRNE(*OPNCLO)
```

Create Labels:
todo

Create Index:  
Increases the performance of Decoder schema lookups.
```
CREATE INDEX @CDCJRN.SCHEMAHIST_LOOKUP
ON @CDCJRN.SCHEMAHIST (TABLENAME);
```

# Program Source

## CDCSTRMR
Schema functionality has not been validated.
```
       //*****************************************************************************************//
       //  Author: Dan Mohler                                                                     //
       //  Project: J420 - Tire Rack CDC Solution                                                 //
       //  Description: Streams data from file journals to variant's SQL table for decoding.      //
       //                                                                                         //
       //  Parameters: Variant (15 characters)                                                    //
       //  Called By: CDCSTRMR                                                                    //
       //*****************************************************************************************//
       // Date      ¦Programmer ¦Mod       ¦Description                                           //
       //-----------¦-----------¦----------¦------------------------------------------------------//
       // 05/08/2026¦ DAM       ¦ J420     ¦Created                                               //
       //                                                                                         //
       //*****************************************************************************************//
       //                                    SCREEN DISPLAY                                       //
       //*****************************************************************************************//
       //*****************************************************************************************//
       //*****************************************************************************************//
       //                                    COMPILER OPTIONS                                     //
       //*****************************************************************************************//
        Ctl-Opt DFTACTGRP(*NO)          // Needed for internal procedures.
                DEBUG(*CONSTANTS)       // Can evaluate name constants while debugging.
                OPTION(*NODEBUGIO)      // Debug version won't show I and O lines.
                BNDDIR('QC2LE')         // Doesn't hurt to keep it.
                BNDDIR('QTCP/QTMMSNDM') // Ecomm library related.
                BNDDIR('PTBNDDIR')      // LogPro Service Job Modules
                BNDDIR('ZZBNDDIR')      // DPS Service Job Modules
                ;
       //*****************************************************************************************//
       //                                          FILES                                          //
       //*****************************************************************************************//
         Dcl-F CDCPARAMP    Keyed Usage(*Input : *Output : *Update); // Parameters
         Dcl-F CDCLCKP      Keyed Usage(*Input : *Output : *Update); // Needed to lock record
         Dcl-F CDCLOGP      Keyed Usage(*Input : *Output : *Update); // Logging
       //*****************************************************************************************//
       //                                       PROTOTYPES                                        //
       //*****************************************************************************************//
         // Sleep for the specified number of seconds
         Dcl-Pr Sleep         Uns(10)               ExtProc('sleep');
           xxSeconds          Uns(10)       Value;
         End-Pr;

       //*****************************************************************************************//
       //                                        VARIABLES                                        //
       //*****************************************************************************************//
         Dcl-S SQLErrorStatement                Char(300);
         Dcl-S SQLErrorMessage                  Char(500);
         Dcl-S SQLErrorLength                   Packed(3:0);
         Dcl-S messageID                        Char(7);

         // Environment
         Dcl-S currentSystem                    Char(4);
         Dcl-S isQA                             Ind          Inz(*Off);
         Dcl-S isLive                           Ind          Inz(*Off);

         // Timing
         Dcl-S operationStart                   Timestamp;
         Dcl-S operationEnd                     Timestamp;
         Dcl-S journalTimestamp                 Timestamp;
         Dcl-S elapsedTime                      Packed(15:0);
         Dcl-S sleepTime                        Packed(5:0);

         Dcl-S failures                         Packed(3:0)  Inz(0);
         Dcl-S environmentLibrary               Varchar(10);
         Dcl-S globalSequenceNumberPrefix       Packed(25:0);
         Dcl-S variantName                      Varchar(15);
         Dcl-S outputStatement                  Varchar(32000);
         Dcl-S fileChangesStatement             Varchar(32000);
         Dcl-S endSequenceStatement             Varchar(32000);
         Dcl-S endSequenceStatementTest         Varchar(32000);
         Dcl-S variantFiles                     Varchar(4000);

         Dcl-S currentGlobalSequenceNumber      Packed(25:0);
         Dcl-S currentSequenceNumber            Packed(21:0);
         Dcl-S currentEntryTimestamp            Timestamp;
         Dcl-S currentFileName                  Varchar(10);
         Dcl-S currentFileSchema                Varchar(10);
         Dcl-S changedFilesCount                Packed(3:0);
         Dcl-S index                            Packed(3:0);

       //*****************************************************************************************//
       //                                        CONSTANTS                                        //
       //*****************************************************************************************//
         Dcl-C @SQLEOFMsg '02000';
         Dcl-C @SINGLE_QUOTE '''';
         Dcl-C @DOUBLE_QUOTE '"';
         Dcl-C MAX_GLOBAL_SEQUENCE 9999999999999999999999999;
         Dcl-C MIN_GLOBAL_SEQUENCE 0;
         Dcl-C GLOBAL_SEQUENCE_SHIFT 10000000000000000000000;
         Dcl-C MAX_TIMESTAMP '9999-12-31 00:00:00.000000';

       //*****************************************************************************************//
       //                                    DATA STRUCTURES                                      //
       //*****************************************************************************************//
         // Standard program data structure
         DCL-DS *N PSDS;
           PS@PGM       Char(10)  Pos(1);      // Program Name
           PS@STS       Char(5)   Pos(11);     // Status Code
           PS@DA#       Char(6)   Pos(21);     // Source Statement Sequence
           PS@ERR       Char(7)   Pos(40);     // Error Code
           PS@DAN       Char(10)  Pos(51);     // Message Work Area
           PS@MSG       Char(80)  Pos(91);     // Retrieved Exception Data
           PS@FIL       Char(8)   Pos(201);    // Last File Used
           PS@STM       Char(6)   Pos(228);    // Statement Number
           PS@JNM       Char(10)  Pos(244);    // Job Name
           PS@UNM       Char(10)  Pos(254);    // User Name
           PS@NUM       Zoned(6)  Pos(264);    // Job Number
         End-DS;

         Dcl-Ds dsCDCPARAMP extname('CDCPARAMP' : *All) Qualified End-Ds;
         Dcl-Ds dsCDCLCKP extname('CDCLCKP' : *All) Qualified End-Ds;
         Dcl-Ds dsCDCLOGP extname('CDCLOGP' : *All) Qualified End-Ds;

         DCL-DS ChangedFiles Dim(*Auto:300) Qualified;
           globalSequenceNumber   Packed(25:0);
           entryTimestamp         Timestamp;
           fileName               Varchar(10);
         End-DS;

       //*****************************************************************************************//
       //                                   ENTRY PARAMETERS                                      //
       //*****************************************************************************************//
         Dcl-pi *n;
           xxVariantName                          Char(15);
         End-pi ;
       //*****************************************************************************************//
       //                           M    A    I    N    L    I    N    E                          //
       //*****************************************************************************************//
         Exec SQL Set Option Commit = *None;
         *inlr = *On; // Close files at end of program

         ExSr Init;

           // Lock is held intentionally to prevent duplicate execution
           Monitor;
             Chain (variantName:PS@PGM) CDCLCKP dsCDCLCKP;
             If not %Found(CDCLCKP);
               dsCDCLOGP.CLNOTES = 'Lock could not be obtained in CDCLCKP. ' +
                 'Check file for missing record and verify variant name. ' +
                 'Program Exit.';
               ExSr WriteLog;
               *inh1 = *On;       // Halt indicator H1
               Return;
             EndIf;
           // Exit if message DPS1126 is present
           On-Error;
             dsCDCLOGP.CLNOTES = 'Lock could not be obtained in CDCLCKP. ' +
               'Possible duplicate job for this variant. ' +
               'Check file for held locks. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndMon;

         // Create reusable queries here
         ExSr BuildFileChangedQuery;

         // Main streaming loop
         failures = 0;
         dsCDCPARAMP.PCSTRRETRY = 1;
         DoW failures < dsCDCPARAMP.PCSTRRETRY;

           // Log starting timestamp
           operationStart = %Timestamp(*SYS);

           // Retrieve CDC parameters (CDCPARAMP)
           Chain(N) (variantName) CDCPARAMP dsCDCPARAMP;
           If not %Found(CDCPARAMP);
             dsCDCLOGP.CLNOTES = 'Record not found for variant in CDCPARAMP. ' +
               'Verify variant name and record in CDCPARAMP. Program Exit.';
             ExSr WriteLog;

             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;

           If dsCDCPARAMP.PCENABLED = 'Y';
             // Do nothing
           ElseIf dsCDCPARAMP.PCENABLED = 'N';
             dsCDCLOGP.CLNOTES = 'Graceful shutdown requested. ' +
               'Change PCENABLED in CDCPARAMP before restarting. Program Exit.';
             ExSr WriteLog;
             Return;
           ElseIf dsCDCPARAMP.PCENABLED <> 'Y';
             dsCDCLOGP.CLNOTES = 'Invalid value specified for flag. ' +
               'Change PCENABLED in CDCPARAMP. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;

           // last global sequence number
           globalSequenceNumberPrefix =
             dsCDCPARAMP.PCSEQPRE * GLOBAL_SEQUENCE_SHIFT;

           // Comma separated files into variantFiles
           ExSr RetrieveCDCFileList;

           ExSr BuildJournalQuery;


           // Run streaming query
           Exec SQL
           Execute Immediate :outputStatement;

           journalTimestamp = %Timestamp(*SYS);


           If SQLCode = 0;
             failures = 0;
           ElseIf SQLCode = 100;
             ExSr SleepUntilDelay;
             Iter;
           // Query error
           Else;
             failures += 1;

             ExSr SQLLog;
             dsCDCLOGP.CLNOTES = SQLErrorMessage;
             ExSr WriteLog;
             dsCDCLOGP.CLNOTES = 'Error retrieving journal data. Failure #' +
               %Trim(%Char(failures)) + ' ' +
               'Check query error.';
             ExSr WriteLog;

             // Halt if potential bad data loaded
             If sqlerrd(3) > 0;
             dsCDCLOGP.CLNOTES = 'Error potential bad data loaded. ' +
               'Check query error. ' +
               'Remove data after CDCPARAMP.PCLASTSEQ for variant. ' +
               'Program Exit';
               *inh1 = *On;       // Halt indicator H1
               Return;
             ExSr WriteLog;

             EndIf;

             // Exceed retry limit
             If failures = dsCDCPARAMP.PCSTRRETRY;
               dsCDCLOGP.CLNOTES = 'Error retrieving journal data. ' +
                 'Final Failure. Program Exit.';
               ExSr WriteLog;
               *inh1 = *On;       // Halt indicator H1
               Return;
             EndIf;

           EndIf;

           // Check for files with changed schema
           ExSr CheckFileChanges;


           If changedFilesCount > 0;
            ExSr RecordChangedFilesSchema;

           EndIf;

           // Get ending sequence number to record
           ExSr EndingSequenceQuery;



           // Retrieve CDC parameters to change sequence number
           Chain (variantName) CDCPARAMP dsCDCPARAMP;
           If not %Found(CDCPARAMP);
             dsCDCLOGP.CLNOTES = 'Record not found for variant in CDCPARAMP. ' +
               'Verify variant name and record in CDCPARAMP. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;

           dsCDCPARAMP.PCLASTSEQ = currentSequenceNumber;
           Update CDCPARAMF1 %Fields(dsCDCPARAMP.PCLASTSEQ);


           ExSr SleepUntilDelay;


         EndDo;


         Return;

       //*****************************************************************************************//
       // init - initialization routine                                                           //
       //*****************************************************************************************//
         BegSr Init;

           variantName = %Trim(%Upper(xxVariantName));

             dsCDCLOGP.CLNOTES = 'Program started.';
             ExSr WriteLog;

           If variantName = '';
             dsCDCLOGP.CLNOTES = 'Variant name cannot be blank. ' +
               'Check variant parameter. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;

           Exec Sql
             SELECT upper(substring(cdfl50, 1, 4))
             INTO :currentSystem
             FROM blcompp
             INNER JOIN rtwhcntrlp
             ON cdcono = rtwhrtlco#;
             If SQLCode = 0;
               // Do nothing if successful
             ElseIf SQLCode = 100;
               // Fail if record not found
               ExSr SQLLog;
               dsCDCLOGP.CLNOTES = SQLErrorMessage;
               ExSr WriteLog;
               dsCDCLOGP.CLNOTES = 'Environment cannot be determined due to ' +
                 'missing record in BLCOMPP. ' +
                 'Check query error. Program Exit.';
               ExSr WriteLog;
               *inh1 = *On;       // Halt indicator H1
             Else;
               ExSr SQLLog;
               dsCDCLOGP.CLNOTES = SQLErrorMessage;
               ExSr WriteLog;
               dsCDCLOGP.CLNOTES = 'Environment cannot be determined due to ' +
                 'query error with BLCOMPP. ' +
                 'Check query error. Program Exit.';
               ExSr WriteLog;
               *inh1 = *On;       // Halt indicator H1
               Return;
             EndIf;

           If currentSystem = 'TEST';
             isQA = *On;
             environmentLibrary = '@CDCJRN';
           ElseIf currentSystem = 'LIVE';
             isLive = *On;
             environmentLibrary = 'CDCJRN';
           EndIf;

           Exec SQL SET CURRENT SCHEMA :environmentLibrary;


         EndSr; // Init

       //*****************************************************************************************//
       // SQLException - Write SQL error information to a variable                                //
       //*****************************************************************************************//
         BegSr SQLLog;

           SQLErrorMessage = 'SQL error log. ' +
                             'SQLCode: ' + %Trim(%Char(SQLCode)) +  ' ' +
                             'SQLState: ' + SQLState + ' ' +
                             'SQLERM: ' + SQLERM + ' ' +
                             'SQLERP: ' + SQLERP + ' ' +
                             'SQLERRD 1-6: '  +
                             %Trim(%Char(SQLERRD(1))) + ' ' +
                             %Trim(%Char(SQLERRD(2))) + ' ' +
                             %Trim(%Char(SQLERRD(3))) + ' ' +
                             %Trim(%Char(SQLERRD(4))) + ' ' +
                             %Trim(%Char(SQLERRD(5))) + ' ' +
                             %Trim(%Char(SQLERRD(6)));

           Exec SQL GET DIAGNOSTICS CONDITION 1
             :SQLErrorStatement = MESSAGE_TEXT;
           If SQLCode <> 0;
             SQLErrorStatement = 'Get Diagnostics Error';
           EndIf;

           SQLErrorMessage = %Trim(SQLErrorMessage) +
                            ' SQL Error Message: ' +
                            SQLErrorStatement;

         EndSr; // SQLLog


       //*****************************************************************************************//
       // BuildJournalQuery - Create query for inserting journal data                             //
       //*****************************************************************************************//
         BegSr BuildJournalQuery;

           // Insert into <library>.<variant>
           outputStatement = 'INSERT INTO ' + %Trim(environmentLibrary) + '.' +
           %Trim(variantName) + ' ' +
           '(' +
           // column names
           'JDD_ID, ' +
           'JD_ENTRY_TIMESTAMP, ' +
           // Only used by CDCSTRMR
           'JD_SEQUENCE_NUMBER, ' +
           'JD_JOURNAL_CODE, ' +
           'JD_JOURNAL_ENTRY_TYPE, ' +
           'JDD_JOURNAL_MEANING, ' +
           'JD_COUNT_OR_RRN, ' +
           'JD_ENTRY_DATA, ' +
           'JD_OBJECT, ' +
           'JDD_FILE_LIBRARY, ' +
           'JDD_FILE_NAME, ' +
           'JDD_FILE_MEMBER, ' +
           'JD_CURRENT_USER, ' +
           'JD_JOB_NAME, ' +
           'JD_JOB_USER, ' +
           'JD_JOB_NUMBER, ' +
           'JD_PROGRAM_NAME' +
           ')' + ' ' +

           'SELECT ' +
           'SEQUENCE_NUMBER' + ' + ' +
             %Char(globalSequenceNumberPrefix) + ', ' +
           'ENTRY_TIMESTAMP, ' +
           'SEQUENCE_NUMBER, ' +
           'JOURNAL_CODE, ' +
           'JOURNAL_ENTRY_TYPE, ' +

           // Decoded journal code JDD_JOURNAL_MEANING
           'CASE ' +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'BR' + @SINGLE_QUOTE +
             ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' ' +
           'Then ' + @SINGLE_QUOTE +
             'Record updated for rollback, before-image' +
             @SINGLE_QUOTE + ' ' +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'DL' + @SINGLE_QUOTE +
             ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' ' +
           'Then '  + @SINGLE_QUOTE + 'Record deleted' + @SINGLE_QUOTE + ' ' +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'DR' + @SINGLE_QUOTE +
             ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' ' +
           'Then ' + @SINGLE_QUOTE + 'Record deleted for rollback' +
             @SINGLE_QUOTE + ' ' +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'IL' + @SINGLE_QUOTE +
             ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' ' +
           'Then ' + @SINGLE_QUOTE + 'Increment record limit' + @SINGLE_QUOTE +
             ' ' +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'PT'  +
             @SINGLE_QUOTE + ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' ' +
           'Then ' + @SINGLE_QUOTE + 'Record inserted' + @SINGLE_QUOTE + ' ' +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'PX' + @SINGLE_QUOTE +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE +
           'Then ' + @SINGLE_QUOTE + 'Record inserted by RRN' + @SINGLE_QUOTE +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'UB' + @SINGLE_QUOTE +
             ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' ' +
           'Then ' + @SINGLE_QUOTE + 'Record updated, before-image' +
             @SINGLE_QUOTE + ' ' +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'UP' + @SINGLE_QUOTE +
             ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' ' +
           'Then ' + @SINGLE_QUOTE + 'Record updated, after-image' +
             @SINGLE_QUOTE + ' ' +

           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'UR' + @SINGLE_QUOTE +
             ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' ' +
           'Then ' + @SINGLE_QUOTE +
             'Record updated for rollback, after-image' +
             @SINGLE_QUOTE + ' ' +

           // Only used by CDCSTRMR
           'When JOURNAL_ENTRY_TYPE = ' + @SINGLE_QUOTE + 'CG' + @SINGLE_QUOTE +
             ' ' +
             'and JOURNAL_CODE = ' + @SINGLE_QUOTE + 'D' + @SINGLE_QUOTE + ' ' +
           'Then ' + @SINGLE_QUOTE +
             'Changed database file' +
             @SINGLE_QUOTE + ' ' +

           'ELSE ' + @SINGLE_QUOTE + @SINGLE_QUOTE +

           'END, ' +

           'COUNT_OR_RRN, ' +
           'ENTRY_DATA, ' +
           'OBJECT, ' +
           'TRIM(SUBSTR(OBJECT, 11, 10)), ' +
           'TRIM(SUBSTR(OBJECT, 1, 10)), ' +
           'TRIM(SUBSTR(OBJECT, 21, 10)), ' +
           'USER_NAME, ' +
           'JOB_NAME, ' +
           'JOB_USER, ' +
           'JOB_NUMBER, ' +
           'PROGRAM_NAME ' +
           'FROM TABLE ( ' +
           'QSYS2.DISPLAY_JOURNAL(' +
           'JOURNAL_LIBRARY => ' +
             @SINGLE_QUOTE + %Trim(dsCDCPARAMP.PCJRNLIB) +
             @SINGLE_QUOTE + ', ' +
           'JOURNAL_NAME => ' +
             @SINGLE_QUOTE + %Trim(dsCDCPARAMP.PCJRNNAME) +
             @SINGLE_QUOTE + ', ' +
           'STARTING_RECEIVER_NAME => ' +
             @SINGLE_QUOTE + '*CURCHAIN' + @SINGLE_QUOTE + ', ' +
           'OBJECT_LIBRARY => ' +
             @SINGLE_QUOTE + '*LIBL' + @SINGLE_QUOTE + ', ' +
           'OBJECT_MEMBER => ' +
             @SINGLE_QUOTE + '*FIRST' + @SINGLE_QUOTE + ', ' +
           'OBJECT_OBJTYPE => ' +
             @SINGLE_QUOTE  + '*FILE' + @SINGLE_QUOTE + ', ' +
           'JOURNAL_CODES => ' +
             @SINGLE_QUOTE + 'D, R' + @SINGLE_QUOTE + ', ' +
           'JOURNAL_ENTRY_TYPES => ' +
             @SINGLE_QUOTE + 'CG, DL, DR, PT, PX, UP, UR' +
             @SINGLE_QUOTE + ', ' +
           // May change each run
           'OBJECT_NAME => ' +
             @SINGLE_QUOTE + variantFiles + @SINGLE_QUOTE + ', ' +
           'STARTING_SEQUENCE => ' + %Char(dsCDCPARAMP.PCLASTSEQ + 1) +
           ')) ' +
           // Prevent *CURCHAIN following descending sequence numbers, if sequence numbers reset
           'WHERE SEQUENCE_NUMBER > ' + %Char(dsCDCPARAMP.PCLASTSEQ);


         EndSr; // BuildJournalQuery


       //*****************************************************************************************//
       // BuildFileChangedQuery - Create query for checking for file change records               //
       //*****************************************************************************************//
         BegSr BuildFileChangedQuery;

           fileChangesStatement = 'SELECT ' +
           'MAX(JDD_ID), ' +
           'MAX(JD_ENTRY_TIMESTAMP), ' +
           'JDD_FILE_NAME ' +
           'FROM ' + %Trim(environmentLibrary) + '.' +
           %Trim(variantName) + ' ' +
           'WHERE JD_JOURNAL_CODE = ' +
             @SINGLE_QUOTE + 'D' + @SINGLE_QUOTE + ' ' +
           'AND JD_JOURNAL_ENTRY_TYPE = ' +
             @SINGLE_QUOTE + 'CG' + @SINGLE_QUOTE + ' ' +
           'GROUP BY JDD_FILE_NAME';

            Exec SQL
            Prepare fileChangesSQLStatement From :fileChangesStatement;
            If SQLCode = 0;
              // Do nothing if successful
            ElseIf SQLCode = 100;
              // Do nothing if no file changes
            Else;
              ExSr SQLLog;
              dsCDCLOGP.CLNOTES = SQLErrorMessage;
              ExSr WriteLog;
              dsCDCLOGP.CLNOTES = 'Error preparing file change cursor. ' +
                'Check query error. Program Exit.';
              ExSr WriteLog;
              *inh1 = *On;       // Halt indicator H1
              Return;
            EndIf;


            Exec SQL
            Declare FileChangesCursor Cursor For
            fileChangesSQLStatement;
            // Declare cursor is not an executable statement and has no error handling

         EndSr; // BuildFileChangedQuery


       //*****************************************************************************************//
       // RecordChangedFilesSchema - Record schema of files that have changed                     //
       //*****************************************************************************************//
         BegSr RecordChangedFilesSchema;

           index = *Zeros;
           DoW index < changedFilesCount;
             index += 1;
             // Transfer to use in SQL
             currentGlobalSequenceNumber =
               ChangedFiles(index).globalSequenceNumber;
             currentEntryTimestamp = ChangedFiles(index).entryTimestamp;
             currentFileName = ChangedFiles(index).fileName;

             // Find library/schema of file
             Exec SQL
             SELECT
               VARCHAR(SYSTABLES.SYSTEM_TABLE_SCHEMA, 10)
             INTO :currentFileSchema
             FROM QSYS2.LIBRARY_LIST_INFO LIBRARY_LIST_INFO
             INNER JOIN QSYS2.SYSTABLES SYSTABLES
             ON LIBRARY_LIST_INFO.SYSTEM_SCHEMA_NAME =
               SYSTABLES.SYSTEM_TABLE_SCHEMA
             WHERE SYSTABLES.SYSTEM_TABLE_NAME = :currentFileName
             ORDER BY LIBRARY_LIST_INFO.ORDINAL_POSITION
             LIMIT 1
             ;
             If SQLCode = 0;
               // Do nothing if successful
             ElseIf SQLCode = 100;
               ExSr SQLLog;
               dsCDCLOGP.CLNOTES = SQLErrorMessage;
               ExSr WriteLog;
               dsCDCLOGP.CLNOTES = 'No schema found for file: ' +
                 currentFileName + ' ' +
                 'Check query error. Program Exit.';
               ExSr WriteLog;
               *inh1 = *On;       // Halt indicator H1
               Return;
             Else;
               ExSr SQLLog;
               dsCDCLOGP.CLNOTES = SQLErrorMessage;
               ExSr WriteLog;
               dsCDCLOGP.CLNOTES = 'Error retrieving schema of file: ' +
                 currentFileName + ' ' +
                 'Check query error. Program Exit.';
               ExSr WriteLog;
               *inh1 = *On;       // Halt indicator H1
               Return;
             EndIf;


             // Insert new schema record
             Exec SQL
             INSERT INTO SCHEMAHIST
             (
               START_TIMESTAMP,
               START_GLOBAL_SEQUENCE,
               END_TIMESTAMP,
               END_GLOBAL_SEQUENCE,
               VARIANT,
               TABLENAME,
               JSON_SCHEMA
             )
             VALUES
             (
               current timestamp,
               :MIN_GLOBAL_SEQUENCE,
               :MAX_TIMESTAMP,
               :MAX_GLOBAL_SEQUENCE,
               :variantName,
               :currentFileName,
             (
             SELECT JSON_ARRAYAGG(
               JSON_OBJECT(
                 'ORDINAL_POSITION' : ORDINAL_POSITION,
                 'COLUMN_NAME' : COLUMN_NAME,
                 'DATA_TYPE' : DATA_TYPE,
                 'LENGTH' : LENGTH,
                 'NUMERIC_SCALE' : IFNULL(NUMERIC_SCALE, 0),
                 'STORAGE' : STORAGE,
                 'CCSID' : IFNULL(CCSID, 0),
                 'COLUMN_HEADING' : VARCHAR(COLUMN_HEADING)
               )
               ORDER BY ORDINAL_POSITION
             ) AS DOC
             FROM QSYS2.SYSCOLUMNS
             WHERE TABLE_NAME = :currentFileName
             AND TABLE_SCHEMA = :currentFileSchema
             LIMIT 1
             )
             );
             If SQLCode = 0;
               // Do nothing if successful
             ElseIf SQLCode = 100;
               ExSr SQLLog;
               dsCDCLOGP.CLNOTES = SQLErrorMessage;
               ExSr WriteLog;
               dsCDCLOGP.CLNOTES = 'No schema record was inserted. ' +
                 'Check query error. Program Exit.';
               ExSr WriteLog;
               *inh1 = *On;       // Halt indicator H1
               Return;
             Else;
               ExSr SQLLog;
               dsCDCLOGP.CLNOTES = SQLErrorMessage;
               ExSr WriteLog;
               dsCDCLOGP.CLNOTES = 'Error inserting schema record. ' +
                 'Check query error. Program Exit.';
               ExSr WriteLog;
               *inh1 = *On;       // Halt indicator H1
               Return;
             EndIf;


           EndDo;


         EndSr; // RecordChangedFilesSchema


       //*****************************************************************************************//
       // SleepUntilDelay - Sleep until streaming delay time is reached                           //
       //*****************************************************************************************//
         BegSr SleepUntilDelay;

           // Measure elapsed time, round to nearest second
           // streaming delay - elapsed time
           operationEnd = %Timestamp(*SYS);
           elapsedTime = %Diff(operationEnd : operationStart : *SECONDS);
           sleepTime = dsCDCPARAMP.PCSTRDELAY - elapsedTime;

           // sleep until stream delay is reached
           If sleepTime > 0;
             Sleep(sleepTime);
           EndIf;

         EndSr; // SleepUntilDelay


       //*****************************************************************************************//
       // WriteLog - Add default entries and write record to log file                             //
       //*****************************************************************************************//
         BegSr WriteLog;

           // CDC Variant Name
           dsCDCLOGP.CLVARIANT = variantName;

           // This program does not submit logs for other programs
           // so submitted job info and log job info are the same.

           // Submitting job information
           // Submiting Job Name
           dsCDCLOGP.CLSBMJOB = PS@JNM;
           // Submitting Job User
           dsCDCLOGP.CLSBMUSER = PS@UNM;
           // Submitting Job Number
           dsCDCLOGP.CLSBMNUM = PS@NUM;

           // Log job information
           // Log Job Name
           dsCDCLOGP.CLLOGJOB = PS@JNM;
           // Log Job User
           dsCDCLOGP.CLLOGUSER = PS@UNM;
           // Log Job Number
           dsCDCLOGP.CLLOGNUM = PS@NUM;

           // Log data
           // Entry Timestamp
           dsCDCLOGP.CLENTRY = %Timestamp(*SYS);
           // CLNOTES Log Text (log specific)

           // IFS Data
           // File being Decoded (not used by program)
           dsCDCLOGP.CLFILE = *Blanks;
           // Records in IFS File (not used by program)
           dsCDCLOGP.CLFRECORDS = *Zeros;
           // First Record Journal Time (not used by program)
           dsCDCLOGP.CLFJRNSTRT = z'0001-01-01-00.00.00';
           // Last Record Journal Time (not used by program)
           dsCDCLOGP.CLFJRNEND = z'0001-01-01-00.00.00';
           // IFS Size Estimate (Bytes) (not used by program)
           dsCDCLOGP. CLFSIZE = *Zeros;

           Write CDCLOGF1 dsCDCLOGP;
         EndSr; // WriteLog


       //*****************************************************************************************//
       // RetrieveCDCFileList - Retrieve CDC files list for journal data                          //
       //*****************************************************************************************//
         BegSr RetrieveCDCFileList;

           Exec SQL
           SELECT LISTAGG(TRIM(CFFILE), ', ')
           INTO :variantFiles
           FROM CDCFILEP
           WHERE CFVARIANT = :variantName;
           // Any error or warning is a failure.
           // No data is also a failure.
           If SQLCode <> 0;
             ExSr SQLLog;
             dsCDCLOGP.CLNOTES = SQLErrorMessage;
             ExSr WriteLog;
             dsCDCLOGP.CLNOTES = 'Error retrieving data from CDCFILEP ' +
               'for variantFiles. ' +
               'Verify CDCFILEP data for variant and check query error. ' +
               'Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;


         EndSr; // RetrieveCDCFileList


       //*****************************************************************************************//
       // EndingSequenceQuery - Build and execute query for last sequence number written          //
       //*****************************************************************************************//
         BegSr EndingSequenceQuery;

           endSequenceStatementTest = 'SELECT ' +
           'A.JD_SEQUENCE_NUMBER ' +
           'FROM ' + %Trim(environmentLibrary) + '.' +
           %Trim(variantName) + ' A ' +
           'WHERE A.JDD_ID = ' +
           '(' +
             'SELECT ' +
             'MAX(B.JDD_ID) ' +
             'FROM ' + %Trim(environmentLibrary) + '.' +
             %Trim(variantName) + ' B ' +
           ') ' +
           'LIMIT 1';

           endSequenceStatement = 'VALUES ' +
           '(' +
             'SELECT ' +
             'A.JD_SEQUENCE_NUMBER ' +
             'FROM ' + %Trim(environmentLibrary) + '.' +
             %Trim(variantName) + ' A ' +
             'WHERE A.JDD_ID = ' +
             '(' +
               'SELECT ' +
               'MAX(B.JDD_ID) ' +
               'FROM ' + %Trim(environmentLibrary) + '.' +
               %Trim(variantName) + ' B ' +
             ') ' +
             'FETCH FIRST 1 ROW ONLY) INTO ?';

           Exec SQL
           Prepare EndSequenceStatementCursor From :endSequenceStatement;
           If SQLCode = 0;
             // Do nothing if successful
           ElseIf SQLCode = 100;
             // Do nothing if no file changes
           Else;
             ExSr SQLLog;
             dsCDCLOGP.CLNOTES = SQLErrorMessage;
             ExSr WriteLog;
             dsCDCLOGP.CLNOTES = 'Error preparing end sequence cursor. ' +
               'Check query error. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;


           Exec SQL
           Execute EndSequenceStatementCursor using :currentSequenceNumber;
           If SQLCode = 0;
             // Do nothing if successful
           ElseIf SQLCode = 100;
             ExSr SQLLog;
             dsCDCLOGP.CLNOTES = SQLErrorMessage;
             ExSr WriteLog;
             dsCDCLOGP.CLNOTES = 'End sequence could not be retrieved. ' +
               'Check query error. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           Else;
             ExSr SQLLog;
             dsCDCLOGP.CLNOTES = SQLErrorMessage;
             ExSr WriteLog;
             dsCDCLOGP.CLNOTES = 'Error executing end sequence statement. ' +
               'Check query error. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;

         EndSr; // EndingSequenceQuery


       //*****************************************************************************************//
       // CheckFileChanges - Retrieve any changes to file schema                                  //
       //*****************************************************************************************//
         BegSr CheckFileChanges;

           Exec SQL
           Open FileChangesCursor;
           If SQLCode = 0;
             // Do nothing if successful
           ElseIf SQLCode = 100;
             // Do nothing if no file changes
           Else;
             ExSr SQLLog;
             dsCDCLOGP.CLNOTES = SQLErrorMessage;
             ExSr WriteLog;
             dsCDCLOGP.CLNOTES = 'Error opening file change cursor. ' +
               'Check query error. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;

           Exec SQL
           Fetch Next From FileChangesCursor
           For 300 Rows
           Into :ChangedFiles;
           If SQLCode = 0;
             // Do nothing if successful
           ElseIf SQLCode = 100;
             // Do nothing if no file changes
           Else;
             ExSr SQLLog;
             dsCDCLOGP.CLNOTES = SQLErrorMessage;
             ExSr WriteLog;
             dsCDCLOGP.CLNOTES = 'Error retrieving file changes. ' +
               'Check query error. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;

           changedFilesCount = sqlErrd(3);

           Exec SQL
           Close FileChangesCursor;
           If SQLCode = 0;
             // Do nothing if successful
           ElseIf SQLCode = 100;
             // Do nothing if no file changes
           Else;
             ExSr SQLLog;
             dsCDCLOGP.CLNOTES = SQLErrorMessage;
             ExSr WriteLog;
             dsCDCLOGP.CLNOTES = 'Error closing file change cursor. ' +
               'Check query error. Program Exit.';
             ExSr WriteLog;
             *inh1 = *On;       // Halt indicator H1
             Return;
           EndIf;

         EndSr; // CheckFileChanges
 
```

## CDCILOADR Initial Load Program
Has not been created. Would use same ooutput format as CDCDECWRKR without journal data.

## CDCDECCTLR Decoder Controller Program
Program stub.
```
       //*****************************************************************************************//
       //  Author: Lee Westerink                                                                  //
       //  Project: J420 - Create Tire Rack CDC Solution                                          //
       //  Description:                                                                           //
       //                                                                                         //
       //  Parameters:                                                                            //
       //  Called By:                                                                             //
       //*****************************************************************************************//
       // Date      ¦Programmer ¦Mod       ¦Description                                           //
       //-----------¦-----------¦----------¦------------------------------------------------------//
       // 07/20/2026¦ LGW       ¦          ¦Created                                               //
       //                                                                                         //
       //*****************************************************************************************//
       //                                    SCREEN DISPLAY                                       //
       //*****************************************************************************************//
       //*****************************************************************************************//
       //*****************************************************************************************//
       //                                    COMPILER OPTIONS                                     //
       //*****************************************************************************************//
        Ctl-Opt DFTACTGRP(*NO)          // Needed for internal procedures.
                DEBUG(*CONSTANTS)       // Can evaluate name constants while debugging.
                OPTION(*NODEBUGIO)      // Debug version won't show I and O lines.
                BNDDIR('QC2LE')         // Doesn't hurt to keep it.
                BNDDIR('QTCP/QTMMSNDM') // Ecomm library related.
                BNDDIR('PTBNDDIR')      // LogPro Service Job Modules
                BNDDIR('ZZBNDDIR')      // DPS Service Job Modules
                ;

       //*****************************************************************************************//
       //                                          FILES                                          //
       //*****************************************************************************************//


       //*****************************************************************************************//
       //                                       PROTOTYPES                                        //
       //*****************************************************************************************//
       //*****************************************************************************************//
       //                                        VARIABLES                                        //
       //*****************************************************************************************//
         // SQL Exception Variables
         Dcl-S SQLErrorStatement   Char(300);
         Dcl-S SQLErrorMessage     Char(512);
         Dcl-S SQLErrorLength      Packed(3:0);
         Dcl-S messageID           Char(7);

         // Environment
         Dcl-S currentSystem       Char(4);
         Dcl-S isQA                Ind          Inz(*Off);
         Dcl-S isLive              Ind          Inz(*Off);
         Dcl-S debugOn             Ind          Inz(*Off);
         Dcl-S errorState          Ind          Inz(*Off);

         //
         Dcl-S startTimestamp      Timestamp;
         Dcl-S lockJobName         Char(10)     Inz(*blanks);

       //*****************************************************************************************//
       //                                    DATA STRUCTURES                                      //
       //*****************************************************************************************//
         // Standard program data structure
         DCL-DS *N PSDS;
           PS@PGM       Char(10)  Pos(1);      // Program Name
           PS@STS       Char(5)   Pos(11);     // Status Code
           PS@DA#       Char(6)   Pos(21);     // Source Statement Sequence
           PS@ERR       Char(7)   Pos(40);     // Error Code
           PS@DAN       Char(10)  Pos(51);     // Message Work Area
           PS@MSG       Char(80)  Pos(91);     // Retrieved Exception Data
           PS@FIL       Char(8)   Pos(201);    // Last File Used
           PS@STM       Char(6)   Pos(228);    // Statement Number
           PS@JNM       Char(10)  Pos(244);    // Job Name
           PS@UNM       Char(10)  Pos(254);    // User Name
           PS@NUM       Zoned(6)  Pos(264);    // Job Number
         End-DS;

         // Program parameters
         Dcl-DS paramP            Qualified;
           variant                Varchar(15);
           journalLibrary         Varchar(10);
           journalName            Varchar(10);
           streamDelay            Packed(5:0);
           decodeDelay            Packed(5:0);
           streamRetries          Packed(3:0);
           decodeRetries          Packed(3:0);
           decodeJobs             Packed(3:0);
           sequencePrefix         Packed(4:0);
           lastSequenceNumber     Packed(21:0);
           enabled                Char(1);
         End-DS;

       //*****************************************************************************************//
       //                           M    A    I    N    L    I    N    E                          //
       //*****************************************************************************************//
         Exec SQL Set Option Commit = *None;
         *inlr = *On; // Close files at end of program


         // TODO - log program start
         startTimestamp = %Char(%Timestamp(): *ISO0);

       //Exec Sql

         // Initialize - check environment
         ExSr Init;

         // This program will run continuously unless there is an error
         DoW not errorState;

         // TODO - load CDCPARAMP
         ExSr LoadParameters;

         // Check CDCPARAMP.PCENABLED - if Y, continue, otherwise exit loop/program
         If paramP.enabled <> 'Y';
           Leave;
         EndIf;
         // TODO - Find available files - move to its own subroutine
         ExSr CheckAvailableFiles;

         // TODO - job launch can move to its own subroutine
         // TODO - loop
         // TODO - Check job status - where to store jobs?
         // TODO - look at CDCLOGP for previous jobs

         // TODO - if less than five jobs, launch job
         // TODO - set job status

         // TODO - end loop

         // TODO - end loop
         EndDo;
         // Release lock
         ExSr ReleaseLock;

         Return;


       //*****************************************************************************************//
       // init - initialization routine                                                           //
       //*****************************************************************************************//
         BegSr Init;

           ExSr AcquireLock;

           // Check which environment we are in
           Exec Sql
             SELECT upper(substring(cdfl50, 1, 4))
             INTO :currentSystem
             FROM blcompp
             INNER JOIN rtwhcntrlp
             ON cdcono = rtwhrtlco#;
           If SQLCode < 0 or SQLCode >= 100;
             ExSr SQLException;
           EndIf;

           Monitor;
             If xxDebug = 'T' Or xxDebug = 't';
               debugOn = *On;
             Else;              // for clarity - debugOn* initializes to *Off
               debugOn = *Off;
             EndIf;
           // If the parameter was not passed, we will get an error
           On-Error *All;
             debugOn = *Off;
           Endmon;

         EndSr; // Init

       //*****************************************************************************************//
       //  AcquireLock - check whether another copy of CDCDECCTRL is running                      //
       //*****************************************************************************************//
         BegSr AcquireLock;
           // Check CDCLOCKP - if locked, CDCDECCTLR is already running, so exit
           Exec Sql
             SELECT JLJOB
             INTO :lockJobName
             FROM CDCLCKP
             WHERE JLJOB = 'CDCDECCTLR'
             FETCH FIRST 1 ROW ONLY
             ;
           If SQLCode < 0 or SQLCode >= 100;
             ExSr SQLException;
           EndIf;

           // If the lock exists, end
           If lockJobName = 'CDCDECCTLR';
             // TODO - log that lock exists

             Return;
             // Acquire lock
             Else;
               Exec Sql
                 INSERT INTO CDCLCKP
                 (JLVARIANT, JLJOB)
                 VALUES ('ALL', 'CDCDECCTLR')
                 ;
             If SQLCode < 0 or SQLCode >= 100;
               ExSr SQLException;
             EndIf;
           EndIf;
         EndSr;

       //*****************************************************************************************//
       // ReleaseLock - Remove lock from CDCDECCTLR                                               //
       //*****************************************************************************************//
         BegSr ReleaseLock;

           Exec SQL
             DELETE FROM CDCLCKP
             WHERE JLJOB = 'CDCDECCTLR'
             ;
           If SQLCode < 0 or SQLCode >= 100;
             ExSr SQLException;
           EndIf;
         // TODO - additional error handling

         EndSr;

       //*****************************************************************************************//
       // SQLException - Write SQL error message to system operator and end the program           //
       //*****************************************************************************************//
         BegSr SQLException;

           // Build message (limit of 512 characters)
           SQLErrorMessage = %Trim(ps@pgm) +
                             ' had an unhandled Exec SQL error. &N ' +
                             'SQLCode: ' + %Trim(%Char(SQLCode)) + ' &N ' +
                             'SQLState: ' + SQLState + ' &N ' +
                             'SQLERM: ' + SQLERM + ' &N ' +
                             'SQLERP: ' + SQLERP + ' &N ' +
                             'SQLERRD 1-6: '  +
                             %Trim(%Char(SQLERRD(1))) + ' ' +
                             %Trim(%Char(SQLERRD(2))) + ' ' +
                             %Trim(%Char(SQLERRD(3))) + ' ' +
                             %Trim(%Char(SQLERRD(4))) + ' ' +
                             %Trim(%Char(SQLERRD(5))) + ' ' +
                             %Trim(%Char(SQLERRD(6))) + ' &N';

           Exec SQL GET DIAGNOSTICS CONDITION 1
             :SQLErrorStatement = MESSAGE_TEXT;
           If SQLCode < 0 or SQLCode >= 100;
             SQLErrorStatement = 'Get Diagnostics Error';
           EndIf;

           SQLErrorMessage = %Trim(SQLErrorMessage) +
                            ' SQL Error Message: ' +
                            SQLErrorStatement;

           SQLErrorLength = %Len(%Trim(SQLErrorMessage));

           If debugOn;
             messageID = 'MSG0006';
           Else;
             messageID = 'MSG0005';
           EndIf;

           // Send message to QSYSOPR
           Exec SQL
             CALL QSYS2.SEND_MESSAGE(
               MESSAGE_ID => :messageID,
               MESSAGE_LENGTH => :SQLErrorLength,
               MESSAGE_TEXT => :SQLErrorMessage,
               MESSAGE_FILE_LIBRARY => '*LIBL',
               MESSAGE_FILE => 'DPSMSG'
             );

         // TODO - change behavior here? Maybe end program via errorState = *On
           *inh1 = *On;       // Halt indicator H1
           Return;
         EndSr; // SQLException

       //*****************************************************************************************//
       // LoadParameters - Load parameters from CDCPARAMP                                         //
       //*****************************************************************************************//
         BegSr LoadParameters;
           // Get variables for CDCPARAMP
           Exec SQL
             SELECT PCVARIANT,
                    PCJRNLIB,
                    PCJRNNAME,
                    PCSTRDELAY,
                    PCDECDELAY,
                    PCSTRRETRY,
                    PCDECRETRY,
                    PCDECJOB,
                    PCSEQPRE,
                    PCLASTSEQ,
                    PCENABLED
             INTO :paramP
             FROM CDCPARAMP
             WHERE PCVARIANT = :xxVariant
             ;
         // TODO - SQL error handling here

         // Get global sequence number
           globalSequenceNumber = GLOBAL_SEQUENCE_SHIFT * paramP.sequencePrefix
                                + paramP.lastSequenceNumber
                                ;
         EndSr;

       //*****************************************************************************************//
       // CheckAvailableFiles                                                                     //
       //*****************************************************************************************//
         BegSr CheckAvailableFiles;
           Exec SQL
             DECLARE AvailableFiles CURSOR FOR
             SELECT CFFILE
               FROM CDCFILEP
               ;
         If SQLCode < 0 or SQLCode >= 100;
           ExSr SQLException;
         EndIf;
         // TODO - additional error handling

         EndSr; 
```

## CDCDECWRKR Decoder Worker Program
Schema and output format has not been validated.
```
       //*****************************************************************************************//
       //  Author: Lee Westerink                                                                  //
       //  Project: J420 - Create Tire Rack CDC Solution                                          //
       //  Description:                                                                           //
       //                                                                                         //
       //  Parameters:                                                                            //
       //  Called By:                                                                             //
       //*****************************************************************************************//
       // Date      ¦Programmer ¦Mod       ¦Description                                           //
       //-----------¦-----------¦----------¦------------------------------------------------------//
       // 06/22/2026¦ LGW       ¦          ¦Created                                               //
       //                                                                                         //
       //*****************************************************************************************//
       //                                    SCREEN DISPLAY                                       //
       //*****************************************************************************************//
       //*****************************************************************************************//
       //*****************************************************************************************//
       //                                    COMPILER OPTIONS                                     //
       //*****************************************************************************************//
        Ctl-Opt DFTACTGRP(*NO)          // Needed for internal procedures.
                DEBUG(*CONSTANTS)       // Can evaluate name constants while debugging.
                OPTION(*NODEBUGIO)      // Debug version won't show I and O lines.
                BNDDIR('QC2LE')         // Doesn't hurt to keep it.
                BNDDIR('QTCP/QTMMSNDM') // Ecomm library related.
                BNDDIR('PTBNDDIR')      // LogPro Service Job Modules
                BNDDIR('ZZBNDDIR')      // DPS Service Job Modules
                ;

       //*****************************************************************************************//
       //                                          FILES                                          //
       //*****************************************************************************************//
       //*****************************************************************************************//
       //                                       PROTOTYPES                                        //
       //*****************************************************************************************//
       //*****************************************************************************************//
       //                                        VARIABLES                                        //
       //*****************************************************************************************//
         // SQL Exception Variables
         Dcl-S SQLErrorStatement   Char(300);
         Dcl-S SQLErrorMessage     Char(512);
         Dcl-S SQLErrorLength      Packed(3:0);
         Dcl-S messageID           Char(7);

         // Environment
         Dcl-S currentSystem       Char(4);
         Dcl-S debugOn             Ind          Inz(*Off);

         // Program variables
         Dcl-S journalLibrary                   Char(10);
         Dcl-S journalName                      Char(10);
         Dcl-S startingReceiverName             Char(10);
         Dcl-S fileLibrary                      Char(10);
         Dcl-S fileName                         Char(10);
         Dcl-S fileMember                       Char(10);
         Dcl-S startTimestamp                   Timestamp;
         Dcl-S endTimestamp                     Timestamp;
         Dcl-S outputLibrary                    Char(10);
         Dcl-S outputTable                      Char(10);
         Dcl-S position                         Packed(15:0);
         Dcl-S outputStatement                  Varchar(32000);
         Dcl-S labelStatement                   Varchar(32000);
         Dcl-S shortStatement                   Varchar(200);
         Dcl-S fileInfoSize                     Packed(4:0);
         Dcl-S index                            Packed(4:0);
         Dcl-S columnSkipped                    Ind;
         Dcl-S countFile                        Packed(4:0);

         Dcl-S outputClob                       Sqltype(Clob:1000000);
         Dcl-S labelClob                        Sqltype(Clob:1000000);
         Dcl-S csvHeaderLine                    Sqltype(Clob:1000000);

         Dcl-S globalSequenceNumber             Packed(25:0);

         // Current schema column metadata.  These replace the old
         // getFileInfo cursor / fileInfoDS array processing path.
         Dcl-S columnName                       Varchar(128);
         Dcl-S columnHeading                    Varchar(60);
         Dcl-S ordinalPosition                  Packed(10:0);
         Dcl-S dataType                         Varchar(128);
         Dcl-S length                           Packed(10:0);
         Dcl-S scale                            Packed(10:0);
         Dcl-S storage                          Packed(10:0);
         Dcl-S encoding                         Packed(10:0);
         Dcl-S priorOrdinalPosition             Packed(10:0);
         Dcl-S schemaColumnCount                Packed(10:0);
         Dcl-S schemaStatement                  Varchar(32000);
         Dcl-S quotedVariant                    Varchar(64);
         Dcl-S quotedFileLibrary                Varchar(64);
         Dcl-S quotedFileName                   Varchar(64);
         Dcl-S hexPosition                      Packed(15:0);
         Dcl-S hexLength                        Packed(15:0);

         Dcl-S csvHeaderRow                     Int(10);
         Dcl-S csvHeaderPiece                   VarChar(1024);
         Dcl-S csvColumnNamePiece               VarChar(1024);
         Dcl-S csvColumnHeadingPiece            VarChar(1024);
         Dcl-S csvDataTypePiece                 VarChar(1024);
         Dcl-S csvLengthPiece                   VarChar(1024);
         Dcl-S csvNumericScalePiece             VarChar(1024);
         Dcl-S csvFixedHeaderLine               VarChar(2048);
         Dcl-S csvOverwriteMode                 VarChar(10);
         Dcl-S csvDynamicHeaderLine              VarChar(32740);

         // Debug dynamic SQL output
         Dcl-S debugFilePath        Varchar(500);
         Dcl-S debugWriteMode       Varchar(10)  Inz('REPLACE');
         Dcl-S debugSection         Varchar(100);
         Dcl-S debugStatement       Sqltype(Clob:1000000);
         Dcl-S debugPrefix          Varchar(500);
         Dcl-S debugSuffix          Varchar(50);

         Dcl-S exportDirectoryPath  Varchar(500);
         Dcl-S exportFilePath       Varchar(500);
         Dcl-S exportCommand        Varchar(32000);
         Dcl-S runTimestamp         Varchar(26);

         Dcl-S lastTimestampStatement            Varchar(2000);
         Dcl-S lastEntryTimestamp                Timestamp;
         Dcl-S lastEntryTimestampNull            Int(5);
         Dcl-S lastEntryTimestampText            Char(26);
         Dcl-S exportTimestamp                   Varchar(26);

       //*****************************************************************************************//
       //                                        CONSTANTS                                        //
       //*****************************************************************************************//
         Dcl-C @SQLEOFMsg '02000';
         Dcl-C @SINGLE_QUOTE '''';
         Dcl-C @DOUBLE_QUOTE '"';
         Dcl-C MAX_GLOBAL_SEQUENCE 9999999999999999999999999;
         Dcl-C MIN_GLOBAL_SEQUENCE 0;
         Dcl-C GLOBAL_SEQUENCE_SHIFT 10000000000000000000000;
         Dcl-C MAX_TIMESTAMP '9999-12-31 00:00:00';

       //*****************************************************************************************//
       //                                    DATA STRUCTURES                                      //
       //*****************************************************************************************//
         // Standard program data structure
         DCL-DS *N PSDS;
           PS@PGM       Char(10)  Pos(1);      // Program Name
           PS@STS       Char(5)   Pos(11);     // Status Code
           PS@DA#       Char(6)   Pos(21);     // Source Statement Sequence
           PS@ERR       Char(7)   Pos(40);     // Error Code
           PS@DAN       Char(10)  Pos(51);     // Message Work Area
           PS@MSG       Char(80)  Pos(91);     // Retrieved Exception Data
           PS@FIL       Char(8)   Pos(201);    // Last File Used
           PS@STM       Char(6)   Pos(228);    // Statement Number
           PS@JNM       Char(10)  Pos(244);    // Job Name
           PS@UNM       Char(10)  Pos(254);    // User Name
           PS@NUM       Zoned(6)  Pos(264);    // Job Number
         End-DS;


         // Schema information data structure
         Dcl-DS schemaInfoDS      Qualified;
           id                     Int(20);
           startTimestamp         Timestamp;
           startGlobalSequence    Packed(25:0);
           endTimestamp           Timestamp;
           endGlobalSequence      Packed(25:0);
           variant                Varchar(15);
           tableName              Varchar(10);
           jsonSchema             Varchar(3200);
         End-DS;

         // Program parameters
         Dcl-DS paramP            Qualified;
           variant                Varchar(15);
           journalLibrary         Varchar(10);
           journalName            Varchar(10);
           streamDelay            Packed(5:0);
           decodeDelay            Packed(5:0);
           streamRetries          Packed(3:0);
           decodeRetries          Packed(3:0);
           decodeJobs             Packed(3:0);
           sequencePrefix         Packed(4:0);
           lastSequenceNumber     Packed(21:0);
         End-DS;

       //*****************************************************************************************//
       //                                   ENTRY PARAMETERS                                      //
       //*****************************************************************************************//
         Dcl-pi *n;
           xxVariant                               Char(15) Const;
           xxFileLibrary                           Char(10) Const;
           xxFileName                              Char(10) Const;
           xxDebug                                 Char(1) Options(*Nopass);
         End-pi;
       //*****************************************************************************************//
       //                           M    A    I    N    L    I    N    E                          //
       //*****************************************************************************************//
         Exec SQL Set Option Commit = *None;
         *inlr = *On; // Close files at end of program

         ExSr Init;

         // Decode schema history into SCHEMAHISTORY
         ExSr DecodeJSON;

         // Build dynamic SQL and write decoded journal rows to DECODEDJRN
         ExSr CreateStatement;

         // Export decoded journal rows to CSV
         ExSr ExportDecodedJournalCSV;

         Return;

       //*****************************************************************************************//
       // init - initialization routine                                                           //
       //*****************************************************************************************//
         BegSr Init;

           Exec Sql
             SELECT upper(substring(cdfl50, 1, 4))
             INTO :currentSystem
             FROM blcompp
             INNER JOIN rtwhcntrlp
             ON cdcono = rtwhrtlco#;
           If SQLCode < 0 or SQLCode >= 100;
             ExSr SQLException;
           EndIf;

           Monitor;
             If xxDebug = 'T' Or xxDebug = 't';
               debugOn = *On;
             Else;              // for clarity - debugOn* initializes to *Off
               debugOn = *Off;
             EndIf;
           // If the parameter was not passed, we will get an error
           On-Error *All;
             debugOn = *Off;
           Endmon;

           If currentSystem = 'TEST';
             journalLibrary = '@CDCJRN';
           ElseIf currentSystem = 'LIVE';
             journalLibrary = 'CDCJRN';
           EndIf;

           // Use one timestamp for files generated by this run
           runTimestamp = %Char(%Timestamp(): *ISO0);

           // Get variables for CDCPARAMP
           Exec SQL
             SELECT PCVARIANT,
                    PCJRNLIB,
                    PCJRNNAME,
                    PCSTRDELAY,
                    PCDECDELAY,
                    PCSTRRETRY,
                    PCDECRETRY,
                    PCDECJOB,
                    PCSEQPRE,
                    PCLASTSEQ
             INTO :paramP
             FROM CDCPARAMP
             WHERE PCVARIANT = :xxVariant
             ;
         // TODO - SQL error handling here

         // Get global sequence number
           globalSequenceNumber = GLOBAL_SEQUENCE_SHIFT * paramP.sequencePrefix
                                + paramP.lastSequenceNumber
                                ;

         //journalLibrary = paramP.journalLibrary;
           journalName    = paramP.journalName;
           fileLibrary    = xxFileLibrary;
           fileName       = xxFileName;
           outputLibrary  = 'QTEMP';
           outputTable    = 'DECODEDJRN';

         // Set debug file path so we can see dynamic SQL more easily
           debugFilePath =
           '/HOME/DEVLEEW/' +                         // TODO change path and make constant
           %Trim(xxVariant) + '_' +
           %Trim(xxFileName) + '_' +
           %Char(%Timestamp(): *ISO0) +
           '.sql'
           ;

           // Set test output directory for generated files
           exportDirectoryPath = '/HOME/DEVLEEW/';    // TODO change path and make constant

           // Set test output directory for generated files
           exportDirectoryPath = '/HOME/DEVLEEW/';    // TODO change path and make constant


           // Find the timestamp of the last journal record that will be included
           // in the decoded output.
           lastTimestampStatement =
             'SELECT MAX(JD_ENTRY_TIMESTAMP) ' +
             'FROM ' + %Trim(journalLibrary) + '.' + %Trim(xxVariant) + ' ' +
             'WHERE JDD_FILE_LIBRARY = ? ' +
             'AND JDD_FILE_NAME = ? ' +
             'AND JDD_ID <= ? ' +
             'AND JD_JOURNAL_CODE = ''R'' ' +
             'AND JD_JOURNAL_ENTRY_TYPE IN (' +
               '''BR'', ' +
               '''PT'', ' +
               '''PX'', ' +
               '''UB'', ' +
               '''UP'', ' +
               '''UR''' +
             ')';


           Exec SQL
             PREPARE LastTimestampStmt
             FROM :lastTimestampStatement;

           If SQLCode < 0;
             ExSr SQLException;
           EndIf;


           Exec SQL
             DECLARE LastTimestampCursor CURSOR
             FOR LastTimestampStmt;


           Exec SQL
             OPEN LastTimestampCursor
             USING :fileLibrary,
                   :fileName,
                   :globalSequenceNumber;

           If SQLCode < 0;
             ExSr SQLException;
           EndIf;


           Clear lastEntryTimestamp;
           lastEntryTimestampNull = 0;

           Exec SQL
             FETCH LastTimestampCursor
             INTO :lastEntryTimestamp :lastEntryTimestampNull;

           If SQLCode < 0;
             ExSr SQLException;
           EndIf;


           Exec SQL
             CLOSE LastTimestampCursor;

           If SQLCode < 0;
             ExSr SQLException;
           EndIf;


           // MAX returns NULL when no matching journal records exist.
           If lastEntryTimestampNull < 0;

             SND-MSG *ESCAPE
               %Msg(
                 'CPF9898':
                 'QCPFMSG':
                 'No journal timestamp found for variant ' +
                 %Trim(xxVariant) +
                 ', library ' +
                 %Trim(fileLibrary) +
                 ', file ' +
                 %Trim(fileName)
               )
               %Target(*CALLER: 1);

           EndIf;


           // RPG *ISO timestamp format:
           //   2026-07-20-04.35.00.123456
           //
           // Required filename format:
           //   2026-07-20_04:35:00_123456
           lastEntryTimestampText =
             %Char(lastEntryTimestamp: *ISO);

           exportTimestamp =
             %Subst(lastEntryTimestampText: 1: 10) + '_' +
             %Subst(lastEntryTimestampText: 12: 2) + '-' +
             %Subst(lastEntryTimestampText: 15: 2) + '-' +
             %Subst(lastEntryTimestampText: 18: 2) + '_' +
             %Subst(lastEntryTimestampText: 21: 6);


           // Set CSV export file path
           exportFilePath =
             %Trim(exportDirectoryPath) +
             %Trim(exportTimestamp) + '_' +
             %Trim(xxVariant) + '_' +
             %Trim(xxFileName) +
             '.csv';

         //  // Set CSV export file path
         //  exportFilePath =
         //  %Trim(exportDirectoryPath) +
         //  %Trim(xxVariant) + '_' +
         //  %Trim(xxFileName) + '_' +
         //  %Trim(runTimestamp) +
         //  '.csv';

       //  // TODO - do we want to check this one? Depends on how master program calls this
       //  // Check timestamps
       //    If startTimestamp >= endTimestamp;
       //      SND-MSG *ESCAPE %Msg('CPF9898' : 'QCPFMSG' :
       //        'Time period ' + xxStartTimestamp + ' to ' + xxEndTimestamp +
       //        ' is invalid')
       //        %Target(*CALLER : 1);
       //    EndIf;


       //    If endTimestamp > %Timestamp();
       //      SND-MSG *ESCAPE %Msg('CPF9898' : 'QCPFMSG' :
       //        'End timestamp ' + xxEndTimestamp +  ' is in the future')
       //        %Target(*CALLER : 1);
       //    EndIf;

         EndSr; // Init

       //*****************************************************************************************//
       // SQLException - Write SQL error message to system operator and end the program           //
       //*****************************************************************************************//
         BegSr SQLException;

           // Build message (limit of 512 characters)
           SQLErrorMessage = %Trim(ps@pgm) +
                             ' had an unhandled Exec SQL error. &N ' +
                             'SQLCode: ' + %Trim(%Char(SQLCode)) + ' &N ' +
                             'SQLState: ' + SQLState + ' &N ' +
                             'SQLERM: ' + SQLERM + ' &N ' +
                             'SQLERP: ' + SQLERP + ' &N ' +
                             'SQLERRD 1-6: '  +
                             %Trim(%Char(SQLERRD(1))) + ' ' +
                             %Trim(%Char(SQLERRD(2))) + ' ' +
                             %Trim(%Char(SQLERRD(3))) + ' ' +
                             %Trim(%Char(SQLERRD(4))) + ' ' +
                             %Trim(%Char(SQLERRD(5))) + ' ' +
                             %Trim(%Char(SQLERRD(6))) + ' &N';

           Exec SQL GET DIAGNOSTICS CONDITION 1
             :SQLErrorStatement = MESSAGE_TEXT;
           If SQLCode < 0 or SQLCode >= 100;
             SQLErrorStatement = 'Get Diagnostics Error';
           EndIf;

           SQLErrorMessage = %Trim(SQLErrorMessage) +
                            ' SQL Error Message: ' +
                            SQLErrorStatement;

           SQLErrorLength = %Len(%Trim(SQLErrorMessage));

           If debugOn;
             messageID = 'MSG0006';
           Else;
             messageID = 'MSG0005';
           EndIf;

           // Send message to QSYSOPR
           Exec SQL
             CALL QSYS2.SEND_MESSAGE(
               MESSAGE_ID => :messageID,
               MESSAGE_LENGTH => :SQLErrorLength,
               MESSAGE_TEXT => :SQLErrorMessage,
               MESSAGE_FILE_LIBRARY => '*LIBL',
               MESSAGE_FILE => 'DPSMSG'
             );

           *inh1 = *On;       // Halt indicator H1
           Return;
         EndSr; // SQLException

       //*****************************************************************************************//
       // DecodeJSON - Decode schema information from JSON field in SCHEMAHIST                    //
       //*****************************************************************************************//
         BegSr DecodeJSON;

           // RPG embedded SQL does not allow the host-variable usage we need
           // inside DECLARE GLOBAL TEMPORARY TABLE AS (...).  Build the DGTT
           // declaration dynamically so the selected schema row can be filtered
           // to this variant/library/file before the dynamic decode SQL is generated.
           quotedVariant = @SINGLE_QUOTE + %Trim(xxVariant) + @SINGLE_QUOTE;
           quotedFileLibrary = @SINGLE_QUOTE + %Trim(xxFileLibrary)
           + @SINGLE_QUOTE;
           quotedFileName = @SINGLE_QUOTE + %Trim(xxFileName) + @SINGLE_QUOTE;

           schemaStatement =
             'DECLARE GLOBAL TEMPORARY TABLE SCHEMAHISTORY AS (' +
             ' SELECT ' +
             ' A.ORDINAL_POSITION, ' +
             ' A.COLUMN_NAME, ' +
             ' A.COLUMN_HEADING, ' +
             ' A.DATA_TYPE, ' +
             ' A.LENGTH, ' +
             ' A.NUMERIC_SCALE, ' +
             ' A.STORAGE, ' +
             ' A.CCSID ' +
             ' FROM ' + %Trim(journalLibrary) + '/SCHEMAHIST AS SH, ' +
             ' JSON_TABLE(SH.JSON_SCHEMA FORMAT JSON, ' +
               @SINGLE_QUOTE + 'lax $[*]' + @SINGLE_QUOTE +
             ' COLUMNS (' +
             ' ORDINAL_POSITION INTEGER PATH ' +
               @SINGLE_QUOTE + 'lax $.ORDINAL_POSITION' + @SINGLE_QUOTE + ', ' +
             ' COLUMN_NAME VARCHAR(128) PATH ' +
               @SINGLE_QUOTE + 'lax $.COLUMN_NAME' + @SINGLE_QUOTE + ', ' +
             ' DATA_TYPE VARCHAR(128) PATH ' +
               @SINGLE_QUOTE + 'lax $.DATA_TYPE' + @SINGLE_QUOTE + ', ' +
             ' LENGTH INTEGER PATH ' +
               @SINGLE_QUOTE + 'lax $.LENGTH' + @SINGLE_QUOTE + ', ' +
             ' NUMERIC_SCALE INTEGER PATH ' +
               @SINGLE_QUOTE + 'lax $.NUMERIC_SCALE' + @SINGLE_QUOTE + ', ' +
             ' STORAGE INTEGER PATH ' +
               @SINGLE_QUOTE + 'lax $.STORAGE' + @SINGLE_QUOTE + ', ' +
             ' CCSID INTEGER PATH ' +
               @SINGLE_QUOTE + 'lax $.CCSID' + @SINGLE_QUOTE + ', ' +
             ' COLUMN_HEADING VARCHAR(60) PATH ' +
               @SINGLE_QUOTE + 'lax $.COLUMN_HEADING' + @SINGLE_QUOTE +
             ')) AS A ' +
             ' WHERE SH.VARIANT = ' + quotedVariant +
             ' AND SH.TABLENAME = ' + quotedFileName +
             ' ORDER BY A.ORDINAL_POSITION' +
             ') WITH DATA WITH REPLACE'
             ;

           // Write SQL statement to IFS if debugging
           If debugOn;

             debugSection = 'DecodeJSON - create SCHEMAHISTORY';

             Exec SQL
               Set :debugStatement = :schemaStatement;

             If SQLCode < 0 or SQLCode >= 100;
               ExSr SQLException;
             EndIf;

             ExSr WriteDebugStatement;

           EndIf;

           Exec SQL
             Execute Immediate :schemaStatement;
           If SQLCode < 0;
             ExSr SQLException;
           EndIf;

           Exec SQL
             SELECT COUNT(*)
               INTO :schemaColumnCount
               FROM QTEMP.SCHEMAHISTORY;
           If SQLCode < 0;
             ExSr SQLException;
           EndIf;

           If schemaColumnCount = 0;
             SND-MSG *ESCAPE %Msg('CPF9898' : 'QCPFMSG' :
               'No schema history found for variant ' + %Trim(xxVariant) +
               ' file ' + %Trim(xxFileName))
               %Target(*CALLER : 1);
           EndIf;

         EndSr; // DecodeJSON

       //*****************************************************************************************//
       //  InsertExtraData -  Add in Journal data that does not have valid ENTRY_DATA             //
       //*****************************************************************************************//
         BegSr InsertExtraData;
           // TODO fill in invalid data
         EndSr; // InsertExtraData

       //*****************************************************************************************//
       //  SQLInterpretBIGINT -  Interpret data as big int column                                 //
       //*****************************************************************************************//
         BegSr SQLInterpretBIGINT;


         EndSr; // SQLInterpretBIGINT

       //*****************************************************************************************//
       //  SQLInterpretBINARY -  Interpret data as binary column                                  //
       //*****************************************************************************************//
         BegSr SQLInterpretBINARY;



         EndSr; // SQLInterpretBINARY

       //*****************************************************************************************//
       //  SQLInterpretBLOB -  Interpret data as blob column                                      //
       //*****************************************************************************************//
         BegSr SQLInterpretBLOB;



         EndSr; // SQLInterpretBLOB

       //*****************************************************************************************//
       //  SQLInterpretBOOLEAN -  Interpret data as boolean column                                //
       //*****************************************************************************************//
         BegSr SQLInterpretBOOLEAN;



         EndSr; // SQLInterpretBOOLEAN

       //*****************************************************************************************//
       //  SQLInterpretCHAR -  Interpret data as fixed length character column                    //
       //*****************************************************************************************//
         BegSr SQLInterpretCHAR;

           // Example of column definition:
           // , INTERPRET(SUBSTR(JD_ENTRY_DATA, 100, 3) AS CHAR(3) CCSID 37) AS columnName

           // When there is no char populated, invalid characters are returned.
           // Matching is done on HEX(0), replaced with blanks to match expected field value

           outputStatement += ', CASE ' +
           'When ' +
             'HEX(INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
             // Starting position
             %Char(position) + ', ' +
             // Bytes to substring
             %Char(storage) + ') AS ' +
             // Column data type
             'CHAR(' + %Char(storage) + ') ' +
             // CCSID
             'CCSID ' + %Char(encoding) + ')) ' +
             // equality condition
             ' <> ' + 'REPEAT(' + @SINGLE_QUOTE + '0' + @SINGLE_QUOTE + ', 2*' +
               %Char(storage) + ')'  + ' ' +
           'Then ' +
             'INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
             // Starting position
             %Char(position) + ', ' +
             // Bytes to substring
             %Char(storage) + ') AS ' +
             // Column data type
             'CHAR(' + %Char(storage) + ') ' +
             // CCSID
             'CCSID ' + %Char(encoding) + ') ' +
           'ELSE ' +  @SINGLE_QUOTE + ' ' + @SINGLE_QUOTE + ' ' +
           'END as ' + %Char(columnName);

         EndSr; // SQLInterpretCHAR

       //*****************************************************************************************//
       //  SQLInterpretCLOB -  Interpret data as clob column                                      //
       //*****************************************************************************************//
         BegSr SQLInterpretCLOB;



         EndSr; // SQLInterpretCLOB

       //*****************************************************************************************//
       //  SQLInterpretDATE -  Interpret data as date column                                      //
       //*****************************************************************************************//
         BegSr SQLInterpretDATE;

           // Storage size differs from stated
           storage = 10;

           // Example of column definition:
           // , DATE(INTERPRET(SUBSTR(ENTRY_DATA, 100, 110) AS CHAR(10) CCSID 37)) AS columnName

           // When there is no date populated, invalid characters are returned.
           // Matching is done on date pattern, since field is inconsistent (not blanks)

           outputStatement += ', CASE ' +
           'When ' +
             'INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
             // Starting position
             %Char(position) + ', ' +
             // Bytes to substring
             %Char(storage) + ') AS ' +
             // Column data type
             'CHAR(' + %Char(storage) + ') ' +
             // CCSID
             'CCSID ' + %Char(encoding) + ') ' +
             // equality condition
             ' LIKE ' + @SINGLE_QUOTE + '____-__-__' + @SINGLE_QUOTE + ' ' +
           'Then ' +
             'DATE(INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
             // Starting position
             %Char(position) + ', ' +
             // Bytes to substring
             %Char(storage) + ') AS ' +
             // Column data type
             'CHAR(' + %Char(storage) + ') ' +
             // CCSID
             'CCSID ' + %Char(encoding) + ')) ' +
           'ELSE ' + 'DATE(' + @SINGLE_QUOTE + '0001-01-01' +
             @SINGLE_QUOTE + ')' + ' ' +
           'END as ' + %Char(columnName);


         EndSr; // SQLInterpretDATE

       //*****************************************************************************************//
       //  SQLInterpretDBCLOB -  Interpret data as double byte clob column                        //
       //*****************************************************************************************//
         BegSr SQLInterpretDBCLOB;



         EndSr; // SQLInterpretDBCLOB

       //*****************************************************************************************//
       //  SQLInterpretDECFLOAT -  Interpret data as decimal float column                         //
       //*****************************************************************************************//
         BegSr SQLInterpretDECFLOAT;



         EndSr; // SQLInterpretDECFLOAT

       //*****************************************************************************************//
       //  SQLInterpretDECIMAL -  Interpret data as decimal column (packed source)                //
       //*****************************************************************************************//
         BegSr SQLInterpretDECIMAL;
           // Example of column definition:
           // , INTERPRET(SUBSTR(JD_ENTRY_DATA, 1, 2) AS DECIMAL(2:0)) AS OHCONO

           outputStatement += ', INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
           // Starting position
           %Char(position) + ', ' +
           // Bytes to substring
           %Char(storage) + ') AS ' +
           // Column data type
           'DECIMAL(' + %Char(length) + ', ' +
           %Char(scale) + ')) ' +
           // Column name
           'AS ' + %Char(columnName);

         EndSr; // SQLInterpretDECIMAL

       //*****************************************************************************************//
       //  SQLInterpretFLOAT -  Interpret data as float column                                    //
       //*****************************************************************************************//
         BegSr SQLInterpretFLOAT;



         EndSr; // SQLInterpretFLOAT

       //*****************************************************************************************//
       //  SQLInterpretGRAPHIC -  Interpret data as graphic character (2 byte character) column   //
       //*****************************************************************************************//
         BegSr SQLInterpretGRAPHIC;



         EndSr; // SQLInterpretGRAPHIC

       //*****************************************************************************************//
       //  SQLInterpretINTEGER -  Interpret data as integer column                                //
       //*****************************************************************************************//
         BegSr SQLInterpretINTEGER;



         EndSr; // SQLInterpretINTEGER

       //*****************************************************************************************//
       //  SQLInterpretNUMERIC -  Interpret data as numeric column (zoned source)                 //
       //*****************************************************************************************//
         BegSr SQLInterpretNUMERIC;
           // Example of column definition:
           // , INTERPRET(SUBSTR(JD_ENTRY_DATA, 1, 2) AS NUMERIC(2:0)) AS OHCONO

           outputStatement += ', INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
           // Starting position
           %Char(position) + ', ' +
           // Bytes to substring
           %Char(storage) + ') AS ' +
           // Column data type
           'NUMERIC(' + %Char(length) + ', ' +
           %Char(scale) + ')) ' +
           // Column name
           'AS ' + %Char(columnName);


         EndSr; // SQLInterpretNUMERIC


       //*****************************************************************************************//
       //  SQLInterpretSMALLINT -  Interpret data as small integer column                         //
       //*****************************************************************************************//
         BegSr SQLInterpretSMALLINT;



         EndSr; // SQLInterpretSMALLINT

       //*****************************************************************************************//
       //  SQLInterpretTIME -  Interpret data as time column                                      //
       //*****************************************************************************************//
         BegSr SQLInterpretTIME;

           // Storage size differs from stated
           storage = 8;

           // Example of column definition:
           // , TIME(INTERPRET(SUBSTR(JD_ENTRY_DATA, 100, 8) AS CHAR(8) CCSID 37)) AS columnName

           // When there is no time populated, invalid characters are returned.
           // Matching is done on time pattern, since field is inconsistent (not blanks)

           outputStatement += ', CASE ' +
           'When ' +
             'INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
             // Starting position
             %Char(position) + ', ' +
             // Bytes to substring
             %Char(storage) + ') AS ' +
             // Column data type
             'CHAR(' + %Char(storage) + ') ' +
             // CCSID
             'CCSID ' + %Char(encoding) + ') ' +
             // equality condition
             ' LIKE '+ @SINGLE_QUOTE + '__.__.__' + @SINGLE_QUOTE + ' ' +
           'Then ' +
             'TIME(INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
             // Starting position
             %Char(position) + ', ' +
             // Bytes to substring
             %Char(storage) + ') AS ' +
             // Column data type
             'CHAR(' + %Char(storage) + ') ' +
             // CCSID
             'CCSID ' + %Char(encoding) + ')) ' +
           'ELSE ' + 'TIME(' + @SINGLE_QUOTE + '00.00.00' +
             @SINGLE_QUOTE + ')' + ' ' +
           'END as ' + %Char(columnName);

         EndSr; // SQLInterpretTIME

       //*****************************************************************************************//
       //  SQLInterpretTIMESTMP -  Interpret data as timestamp column                             //
       //*****************************************************************************************//
         BegSr SQLInterpretTIMESTMP;

           // Storage size differs from stated
           storage = 26;

           // Example of column definition:
           // , TIMESTAMP(INTERPRET(SUBSTR(JD_ENTRY_DATA, 100, 26) AS CHAR(26) CCSID 37)) AS columnName

           // When there is no timestamp populated, invalid characters are returned.
           // Matching is done on timestamp pattern, since field is inconsistent (not blanks)

           outputStatement += ', CASE ' +
           'When ' +
             'INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
             // Starting position
             %Char(position) + ', ' +
             // Bytes to substring
             %Char(storage) + ') AS ' +
             // Column data type
             'CHAR(' + %Char(storage) + ') ' +
             // CCSID
             'CCSID ' + %Char(encoding) + ') ' +
             // equality condition
             ' LIKE '+ @SINGLE_QUOTE + '____-__-__-__.__.__.______' +
             @SINGLE_QUOTE + ' ' +
           'Then ' +
             'TIMESTAMP(INTERPRET(SUBSTR(JD_ENTRY_DATA, ' +
             // Starting position
             %Char(position) + ', ' +
             // Bytes to substring
             %Char(storage) + ') AS ' +
             // Column data type
             'CHAR(' + %Char(storage) + ') ' +
             // CCSID
             'CCSID ' + %Char(encoding) + ')) ' +
           'ELSE ' + 'TIMESTAMP(' + @SINGLE_QUOTE +
             '0001-01-01 00:00:00.000000' +
             @SINGLE_QUOTE + ')' + ' ' +
           'END as ' + %Char(columnName);


         EndSr; // SQLInterpretTIMESTMP

       //*****************************************************************************************//
       //  SQLInterpretVARBIN -  Interpret data as variable binary column                         //
       //*****************************************************************************************//
         BegSr SQLInterpretVARBIN;



         EndSr; // SQLInterpretVARBIN

       //*****************************************************************************************//
       //  SQLInterpretVARCHAR -  Interpret data as varying-length character column               //
       //*****************************************************************************************//
         BegSr SQLInterpretVARCHAR;



         EndSr; // SQLInterpretVARCHAR

       //*****************************************************************************************//
       //  SQLInterpretVARG -  Interpret data as varying length graphic character column          //
       //*****************************************************************************************//
         BegSr SQLInterpretVARG;



         EndSr; // SQLInterpretVARG

       //*****************************************************************************************//
       //  SQLInterpretXML -  Interpret data as XML column                                        //
       //*****************************************************************************************//
         BegSr SQLInterpretXML;



         EndSr; // SQLInterpretXML

       //*****************************************************************************************//
       // CreateStatement - Dynamically create decoded journal DGTT from TEST1                   //
       //*****************************************************************************************//
         BegSr CreateStatement;

           Exec SQL
             SET :outputClob = '';
           If SQLCode < 0 or SQLCode >= 100;
             ExSr SQLException;
           EndIf;

           // Build a DGTT that starts with the standard decoded journal columns
           // already present on TEST1.  Then append one decoded data column for
           // every schema-history column that matches the entry parameters.
           outputStatement =
             'DECLARE GLOBAL TEMPORARY TABLE DECODEDJRN AS (' +
             'SELECT JDD_ID' +
             ', JD_ENTRY_TIMESTAMP' +
             ', JD_JOURNAL_CODE' +
             ', JD_JOURNAL_ENTRY_TYPE' +
             ', JDD_JOURNAL_MEANING' +
             ', JD_COUNT_OR_RRN' +
             ', JDD_FILE_LIBRARY' +
             ', JDD_FILE_NAME' +
             ', JDD_FILE_MEMBER' +
             ', JD_CURRENT_USER' +
             ', JD_JOB_NAME' +
             ', JD_JOB_USER' +
             ', JD_JOB_NUMBER' +
             ', JD_PROGRAM_NAME';

           position = 1;
           priorOrdinalPosition = 0;

           DoW *On;

             ExSr ReadNextSchemaColumn;

             If SQLCode = 100;
               Leave;
             EndIf;

             columnSkipped = *Off;

             // Add one decoded SELECT expression for the current schema column.
             Select;

             When dataType = 'CHAR';
               ExSr SQLInterpretCHAR;

             When dataType = 'DATE';
               ExSr SQLInterpretDATE;

             When dataType = 'DECIMAL';
               ExSr SQLInterpretDECIMAL;

             When dataType = 'NUMERIC';
               ExSr SQLInterpretNUMERIC;

             When dataType = 'TIME';
               ExSr SQLInterpretTIME;

             When dataType = 'TIMESTMP' Or dataType = 'TIMESTAMP';
               ExSr SQLInterpretTIMESTMP;

             Other;
               columnSkipped = *On;

             EndSl;

             // Keep the SELECT text below the varchar limit by moving completed
             // chunks into the CLOB as the statement grows.
             If not columnSkipped and %Len(outputStatement) > 30000;

               Exec SQL
                 Set :outputClob = :outputClob CONCAT :outputStatement;
               If SQLCode < 0 or SQLCode >= 100;
                 ExSr SQLException;
               EndIf;

               outputStatement = '';

             EndIf;

             // Even skipped columns occupy space in the journal entry layout.
             position += storage;
             priorOrdinalPosition = ordinalPosition;

           EndDo;

           outputStatement +=
           ' FROM ' + %Trim(journalLibrary) + '.' + %Trim(xxVariant) +
           ' WHERE JDD_FILE_LIBRARY = ' + quotedFileLibrary + ' ' +
           'AND JDD_ID <= ' + %Char(globalSequenceNumber) + ' ' +
           'AND JDD_FILE_NAME = ' + quotedFileName + ' ' +
           'AND JD_JOURNAL_CODE = ' + @SINGLE_QUOTE + 'R' + @SINGLE_QUOTE + ' '
           + 'AND JD_JOURNAL_ENTRY_TYPE in (' +
           @SINGLE_QUOTE + 'BR' + @SINGLE_QUOTE + ', ' +
           @SINGLE_QUOTE + 'PT' + @SINGLE_QUOTE + ', ' +
           @SINGLE_QUOTE + 'PX' + @SINGLE_QUOTE + ', ' +
           @SINGLE_QUOTE + 'UB' + @SINGLE_QUOTE + ', ' +
           @SINGLE_QUOTE + 'UP' + @SINGLE_QUOTE + ', ' +
           @SINGLE_QUOTE + 'UR' + @SINGLE_QUOTE +
           ')) WITH DATA WITH REPLACE';

           Exec SQL
             Set :outputClob = :outputClob CONCAT :outputStatement;
           If SQLCode < 0 or SQLCode >= 100;
             ExSr SQLException;
           EndIf;

           outputStatement = '';

           // Write dynamic SQL to file for easier debugging
           If debugOn;

             debugSection = 'CreateStatement - create DECODEDJRN';

             Exec SQL
               Set :debugStatement = :outputClob;

             If SQLCode < 0 or SQLCode >= 100;
               ExSr SQLException;
             EndIf;

             ExSr WriteDebugStatement;

           EndIf;

           // Run the dynamic statement
           Exec SQL
             Execute Immediate :outputClob;

           If SQLCode < 0;
             ExSr SQLException;
           ElseIf SQLCode = 100;
             SND-MSG *ESCAPE %Msg('CPF9898' : 'QCPFMSG' :
               'No journal data available')
               %Target(*CALLER : 1);
           EndIf;

         EndSr; // CreateStatement



       //*****************************************************************************************//
       //  ReadNextSchemaColumn - Read next decoded schema metadata row without a cursor          //
       //*****************************************************************************************//
         BegSr ReadNextSchemaColumn;

           Clear columnName;
           Clear columnHeading;
           Clear ordinalPosition;
           Clear dataType;
           Clear length;
           Clear scale;
           Clear storage;
           Clear encoding;

           Exec SQL
             SELECT ORDINAL_POSITION,
                    COLUMN_NAME,
                    COLUMN_HEADING,
                    DATA_TYPE,
                    LENGTH,
                    NUMERIC_SCALE,
                    STORAGE,
                    CCSID
               INTO :ordinalPosition,
                    :columnName,
                    :columnHeading,
                    :dataType,
                    :length,
                    :scale,
                    :storage,
                    :encoding
               FROM QTEMP.SCHEMAHISTORY
               WHERE ORDINAL_POSITION =
                 (SELECT MIN(ORDINAL_POSITION)
                    FROM QTEMP.SCHEMAHISTORY
                    WHERE ORDINAL_POSITION > :priorOrdinalPosition);

           If SQLCode < 0;
             ExSr SQLException;
           EndIf;

         EndSr; // ReadNextSchemaColumn

         //*****************************************************************************************//
         // WriteDebugStatement - Write generated dynamic SQL to the IFS                            //
         //*****************************************************************************************//
         BegSr WriteDebugStatement;

           debugPrefix =
             '/* ' + %Trim(debugSection) + ' */';

           debugSuffix = ';';

           Exec SQL
           Set :debugStatement =
           :debugPrefix CONCAT CHR(10)
           CONCAT :debugStatement CONCAT CHR(10)
           CONCAT :debugSuffix CONCAT CHR(10) CONCAT CHR(10);

           If SQLCode < 0 or SQLCode >= 100;
             ExSr SQLException;
           EndIf;

           Exec SQL
           CALL QSYS2.IFS_WRITE_UTF8(
           PATH_NAME   => :debugFilePath,
           LINE        => :debugStatement,
           OVERWRITE   => :debugWriteMode,
           END_OF_LINE => 'LF'
           );

           If SQLCode < 0;
             ExSr SQLException;
           EndIf;

           debugWriteMode = 'APPEND';

         EndSr; // WriteDebugStatement

      //*****************************************************************************************//
      //  ExportDecodedJournalCSV - Write decoded journal table to CSV in the IFS                 //
      //*****************************************************************************************//
         BegSr ExportDecodedJournalCSV;

           // -------------------------------------------------------------------------
           // Write header rows 1-5.
           //
           // Each LISTAGG query returns all dynamic schema metadata for the current
           // row as one complete comma-delimited string.
           //
           //   1 = COLUMN_NAME
           //   2 = COLUMN_HEADING
           //   3 = DATA_TYPE
           //   4 = LENGTH
           //   5 = NUMERIC_SCALE
           // -------------------------------------------------------------------------
           For csvHeaderRow = 1 to 5;

             Clear csvFixedHeaderLine;
             Clear csvDynamicHeaderLine;


             Select;

             // -----------------------------------------------------------------------
             // Header row 1: COLUMN_NAME
             // -----------------------------------------------------------------------
             When csvHeaderRow = 1;

               csvFixedHeaderLine =
                 '"JDD_ID",' +
                 '"JD_ENTRY_TIMESTAMP",' +
                 '"JD_JOURNAL_CODE",' +
                 '"JD_JOURNAL_ENTRY_TYPE",' +
                 '"JDD_JOURNAL_MEANING",' +
                 '"JD_COUNT_OR_RRN",' +
                 '"JDD_FILE_LIBRARY",' +
                 '"JDD_FILE_NAME",' +
                 '"JDD_FILE_MEMBER",' +
                 '"JD_CURRENT_USER",' +
                 '"JD_JOB_NAME",' +
                 '"JD_JOB_USER",' +
                 '"JD_JOB_NUMBER",' +
                 '"JD_PROGRAM_NAME"';

               Exec SQL
                 SELECT COALESCE(
                          ',' ||
                          LISTAGG(
                            CAST(
                              '"' ||
                              REPLACE(
                                REPLACE(
                                  REPLACE(
                                    COALESCE(COLUMN_NAME, ''),
                                    '"',
                                    '""'
                                  ),
                                  CHR(13),
                                  ' '
                                ),
                                CHR(10),
                                ' '
                              ) ||
                              '"'
                              AS VARCHAR(32740)
                            ),
                            ','
                          ) WITHIN GROUP (
                            ORDER BY ORDINAL_POSITION
                          ),
                          ''
                        )
                   INTO :csvDynamicHeaderLine
                   FROM QTEMP.SCHEMAHISTORY
                   WHERE DATA_TYPE IN (
                     'CHAR',
                     'DATE',
                     'DECIMAL',
                     'NUMERIC',
                     'TIME',
                     'TIMESTMP',
                     'TIMESTAMP'
                   );

               If SQLCode < 0;
                 ExSr SQLException;
               EndIf;


             // -----------------------------------------------------------------------
             // Header row 2: COLUMN_HEADING
             // -----------------------------------------------------------------------
             When csvHeaderRow = 2;

               csvFixedHeaderLine =
                 '"JDD ID",' +
                 '"Entry Timestamp",' +
                 '"Journal Code",' +
                 '"Journal Entry Type",' +
                 '"Journal Meaning",' +
                 '"Count Or RRN",' +
                 '"File Library",' +
                 '"File Name",' +
                 '"File Member",' +
                 '"Current User",' +
                 '"Job Name",' +
                 '"Job User",' +
                 '"Job Number",' +
                 '"Program Name"';

               Exec SQL
                 SELECT COALESCE(
                          ',' ||
                          LISTAGG(
                            CAST(
                              '"' ||
                              REPLACE(
                                REPLACE(
                                  REPLACE(
                                    COALESCE(
                                      NULLIF(
                                        TRIM(COLUMN_HEADING),
                                        ''
                                      ),
                                      COLUMN_NAME,
                                      ''
                                    ),
                                    '"',
                                    '""'
                                  ),
                                  CHR(13),
                                  ' '
                                ),
                                CHR(10),
                                ' '
                              ) ||
                              '"'
                              AS VARCHAR(32740)
                            ),
                            ','
                          ) WITHIN GROUP (
                            ORDER BY ORDINAL_POSITION
                          ),
                          ''
                        )
                   INTO :csvDynamicHeaderLine
                   FROM QTEMP.SCHEMAHISTORY
                   WHERE DATA_TYPE IN (
                     'CHAR',
                     'DATE',
                     'DECIMAL',
                     'NUMERIC',
                     'TIME',
                     'TIMESTMP',
                     'TIMESTAMP'
                   );

               If SQLCode < 0;
                 ExSr SQLException;
               EndIf;


             // -----------------------------------------------------------------------
             // Header row 3: DATA_TYPE
             // -----------------------------------------------------------------------
             When csvHeaderRow = 3;

               csvFixedHeaderLine =
                 '"DECIMAL",' +     // JDD_ID DECIMAL(25,0)
                 '"TIMESTAMP",' +   // JD_ENTRY_TIMESTAMP
                 '"CHAR",' +        // JD_JOURNAL_CODE CHAR(1)
                 '"CHAR",' +        // JD_JOURNAL_ENTRY_TYPE CHAR(2)
                 '"VARCHAR",' +     // JDD_JOURNAL_MEANING VARCHAR(50)
                 '"BIGINT",' +      // JD_COUNT_OR_RRN BIGINT(19,0)
                 '"CHAR",' +        // JDD_FILE_LIBRARY CHAR(10)
                 '"CHAR",' +        // JDD_FILE_NAME CHAR(10)
                 '"CHAR",' +        // JDD_FILE_MEMBER CHAR(10)
                 '"VARCHAR",' +     // JD_CURRENT_USER VARCHAR(10)
                 '"VARCHAR",' +     // JD_JOB_NAME VARCHAR(10)
                 '"VARCHAR",' +     // JD_JOB_USER VARCHAR(10)
                 '"VARCHAR",' +     // JD_JOB_NUMBER VARCHAR(6)
                 '"VARCHAR"';       // JD_PROGRAM_NAME VARCHAR(10)

               Exec SQL
                 SELECT COALESCE(
                          ',' ||
                          LISTAGG(
                            CAST(
                              '"' ||
                              REPLACE(
                                REPLACE(
                                  REPLACE(
                                    COALESCE(DATA_TYPE, ''),
                                    '"',
                                    '""'
                                  ),
                                  CHR(13),
                                  ' '
                                ),
                                CHR(10),
                                ' '
                              ) ||
                              '"'
                              AS VARCHAR(32740)
                            ),
                            ','
                          ) WITHIN GROUP (
                            ORDER BY ORDINAL_POSITION
                          ),
                          ''
                        )
                   INTO :csvDynamicHeaderLine
                   FROM QTEMP.SCHEMAHISTORY
                   WHERE DATA_TYPE IN (
                     'CHAR',
                     'DATE',
                     'DECIMAL',
                     'NUMERIC',
                     'TIME',
                     'TIMESTMP',
                     'TIMESTAMP'
                   );

               If SQLCode < 0;
                 ExSr SQLException;
               EndIf;


             // -----------------------------------------------------------------------
             // Header row 4: LENGTH
             // -----------------------------------------------------------------------
             When csvHeaderRow = 4;

               csvFixedHeaderLine =
                 '"25",' +          // JDD_ID DECIMAL(25,0)
                 '"",' +            // JD_ENTRY_TIMESTAMP TIMESTAMP
                 '"1",' +           // JD_JOURNAL_CODE CHAR(1)
                 '"2",' +           // JD_JOURNAL_ENTRY_TYPE CHAR(2)
                 '"50",' +          // JDD_JOURNAL_MEANING VARCHAR(50)
                 '"19",' +          // JD_COUNT_OR_RRN BIGINT(19,0)
                 '"10",' +          // JDD_FILE_LIBRARY CHAR(10)
                 '"10",' +          // JDD_FILE_NAME CHAR(10)
                 '"10",' +          // JDD_FILE_MEMBER CHAR(10)
                 '"10",' +          // JD_CURRENT_USER VARCHAR(10)
                 '"10",' +          // JD_JOB_NAME VARCHAR(10)
                 '"10",' +          // JD_JOB_USER VARCHAR(10)
                 '"6",' +           // JD_JOB_NUMBER VARCHAR(6)
                 '"10"';            // JD_PROGRAM_NAME VARCHAR(10)

               Exec SQL
                 SELECT COALESCE(
                          ',' ||
                          LISTAGG(
                            CAST(
                              '"' ||
                              COALESCE(
                                TRIM(CHAR(LENGTH)),
                                ''
                              ) ||
                              '"'
                              AS VARCHAR(32740)
                            ),
                            ','
                          ) WITHIN GROUP (
                            ORDER BY ORDINAL_POSITION
                          ),
                          ''
                        )
                   INTO :csvDynamicHeaderLine
                   FROM QTEMP.SCHEMAHISTORY
                   WHERE DATA_TYPE IN (
                     'CHAR',
                     'DATE',
                     'DECIMAL',
                     'NUMERIC',
                     'TIME',
                     'TIMESTMP',
                     'TIMESTAMP'
                   );

               If SQLCode < 0;
                 ExSr SQLException;
               EndIf;


             // -----------------------------------------------------------------------
             // Header row 5: NUMERIC_SCALE
             // -----------------------------------------------------------------------
             When csvHeaderRow = 5;

               csvFixedHeaderLine =
                 '"0",' +           // JDD_ID DECIMAL(25,0)
                 '"",' +            // JD_ENTRY_TIMESTAMP
                 '"",' +            // JD_JOURNAL_CODE
                 '"",' +            // JD_JOURNAL_ENTRY_TYPE
                 '"",' +            // JDD_JOURNAL_MEANING
                 '"0",' +           // JD_COUNT_OR_RRN BIGINT(19,0)
                 '"",' +            // JDD_FILE_LIBRARY
                 '"",' +            // JDD_FILE_NAME
                 '"",' +            // JDD_FILE_MEMBER
                 '"",' +            // JD_CURRENT_USER
                 '"",' +            // JD_JOB_NAME
                 '"",' +            // JD_JOB_USER
                 '"",' +            // JD_JOB_NUMBER
                 '""';              // JD_PROGRAM_NAME

               Exec SQL
                 SELECT COALESCE(
                          ',' ||
                          LISTAGG(
                            CAST(
                              '"' ||
                              COALESCE(
                                TRIM(CHAR(NUMERIC_SCALE)),
                                ''
                              ) ||
                              '"'
                              AS VARCHAR(32740)
                            ),
                            ','
                          ) WITHIN GROUP (
                            ORDER BY ORDINAL_POSITION
                          ),
                          ''
                        )
                   INTO :csvDynamicHeaderLine
                   FROM QTEMP.SCHEMAHISTORY
                   WHERE DATA_TYPE IN (
                     'CHAR',
                     'DATE',
                     'DECIMAL',
                     'NUMERIC',
                     'TIME',
                     'TIMESTMP',
                     'TIMESTAMP'
                   );

               If SQLCode < 0;
                 ExSr SQLException;
               EndIf;

             EndSl;


             // Replace the stream file for the first header row. Append the
             // remaining header rows.
             If csvHeaderRow = 1;
               csvOverwriteMode = 'REPLACE';
             Else;
               csvOverwriteMode = 'APPEND';
             EndIf;


             // Write the fixed metadata columns without ending the physical line.
             Exec SQL
               CALL QSYS2.IFS_WRITE_UTF8(
                 PATH_NAME   => :exportFilePath,
                 LINE        => :csvFixedHeaderLine,
                 OVERWRITE   => :csvOverwriteMode,
                 END_OF_LINE => 'NONE'
               );

             If SQLCode < 0;
               ExSr SQLException;
             EndIf;


             // Append every aggregated dynamic metadata column and finish the row.
             Exec SQL
               CALL QSYS2.IFS_WRITE_UTF8(
                 PATH_NAME   => :exportFilePath,
                 LINE        => :csvDynamicHeaderLine,
                 OVERWRITE   => 'APPEND',
                 END_OF_LINE => 'CRLF'
               );

             If SQLCode < 0;
               ExSr SQLException;
             EndIf;

           EndFor;


           // -------------------------------------------------------------------------
           // Append actual DECODEDJRN data rows.
           //
           // Do not use ADDCOLNAM(*SQL), because the first five rows contain the
           // custom metadata headers.
           // -------------------------------------------------------------------------
           exportCommand =
             'CPYTOIMPF ' +
             'FROMFILE(' + %Trim(outputLibrary) + '/' + %Trim(outputTable) +
             ') ' +
             'TOSTMF(' + @SINGLE_QUOTE + %Trim(exportFilePath) + @SINGLE_QUOTE +
             ') ' +
             'MBROPT(*ADD) ' +
             'STMFCCSID(1208) ' +
             'RCDDLM(*CRLF) ' +
             'DTAFMT(*DLM) ' +
             'FLDDLM(' + @SINGLE_QUOTE + ',' + @SINGLE_QUOTE + ') ' +
            // 'STRDLM(*DBLQUOTE) ' +
             'STRESCCHR(*STRDLM)';


           If debugOn;

             debugSection =
               'ExportDecodedJournalCSV - export DECODEDJRN to CSV';

             Exec SQL
               SET :debugStatement = :exportCommand;

             If SQLCode < 0 or SQLCode >= 100;
               ExSr SQLException;
             EndIf;

             ExSr WriteDebugStatement;

           EndIf;


           Exec SQL
             CALL QSYS2.QCMDEXC(:exportCommand);

           If SQLCode < 0;
             ExSr SQLException;
           EndIf;

         EndSr; // ExportDecodedJournalCSV 
```

## CDCMCPR Master Control Program
Not developed in this version.
