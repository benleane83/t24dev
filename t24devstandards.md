## User Guide

# TEMENOS T

# Programming Standards

Information in this document is subject to change without notice.
No part of this document may be reproduced or transmitted in any form or by any means,
electronic or mechanical, for any purpose, without the express written permission of TEMENOS Holdings NV.
Copyright 2005 TEMENOS Holdings NV. All rights reserved.


## Table of Contents


- Application Overview...........................................................................................................................
   - Why coding conventions?................................................................................................................
   - Program Structure............................................................................................................................
- Comments in Programs.......................................................................................................................
- Naming Conventions............................................................................................................................
   - Constants and Variables..................................................................................................................
   - Variable Prefixes............................................................................................................................
   - Subroutine Names and Variables..................................................................................................
   - Standard Variables.........................................................................................................................
   - Standard Abbreviations..................................................................................................................
   - Field Names and Numbers............................................................................................................
- Commons and Inserts........................................................................................................................
- Standard Subroutines........................................................................................................................
- GUI/Desktop/Browser/STP/OFS Compatibility..................................................................................
   - jBASE compatibility issues.............................................................................................................
   - Keywords used as Variables..........................................................................................................
   - FUNCTION & DISPLAY.................................................................................................................
   - Ambiguous THEN & ELSE Statements..........................................................................................
   - CHAR, CHARS, SEQ & SEQS......................................................................................................
   - SUBROUTINE <name>..................................................................................................................
   - Choice between ‘PROGRAM’ & ‘SUBROUTINE’..........................................................................
   - RUNNING.IN.JBASE......................................................................................................................
   - WRITE ON ERROR or DELETE ON ERROR................................................................................
   - Dynamic Array Usage....................................................................................................................
   - Dimensioned array usage..............................................................................................................
   - Keywords Usage............................................................................................................................
   - EQU LIT Usage..............................................................................................................................
   - EQU Usage....................................................................................................................................
   - Warnings in jBASE.........................................................................................................................
   - UV Special routines........................................................................................................................
   - LOCATE statement........................................................................................................................
   - ON GOSUB/ON GOTO..................................................................................................................
- Toolbars in Browser...........................................................................................................................
   - Defining the toolbars......................................................................................................................
   - Building the toolbars in your application.........................................................................................
   - Handling Context Workflow............................................................................................................
- Close of Business Routines...............................................................................................................
   - BATCH Records.............................................................................................................................
   - Code Requirements.......................................................................................................................
   - Summary of Standard Multi - Thread process...............................................................................
- Template Programs...........................................................................................................................
   - TEMPLATE....................................................................................................................................
   - XX.FIELD.DEFINITIONS................................................................................................................
   - XX.CHECK.FIELDS.......................................................................................................................
   - XX.CROSSVAL..............................................................................................................................
   - XX.OVERRIDE...............................................................................................................................
   - XX.ACCOUNTING.........................................................................................................................
   - TEMPLATE.L.................................................................................................................................
   - XX.SUBROUTINE..........................................................................................................................
   - CONV.FILE.ROUTINE.TEMPLATE...............................................................................................
- Performance Considerations.............................................................................................................
- EB.COMPILE – On-Site development...............................................................................................
- ERROR MESSAGE HANDLING.......................................................................................................
   - TRIGGERING AN ERROR MESSAGE..........................................................................................
- Minimum Testing Requirements........................................................................................................
   - jBASE Testing................................................................................................................................
   - Code coverage...............................................................................................................................


Introduction

## Application Overview...........................................................................................................................

This chapter defines the standards that must be adhered to when writing programs that operate in the
T24 environment. The rules are designed to make your code legible, maintainable and operational
within both the T24 and the T24 Graphical User environments.

The structure of T24 is designed around the use of business objects; hence unless these rules are
strictly adhered to your code will not operate correctly if the functionality of the object is increased. T2 4
is a constantly changing product; therefore your edited piece of code written for use at one release
may be completely useless by the next release.

Adherence to the standards means that other people experienced in T24 programming can maintain
your code. Even if you feel that your particular style is superior, remember that the standards allow
other people to support your programs.

### Why coding conventions?................................................................................................................

The main reason for using a consistent set of coding conventions is to standardise the structure and
coding style of the T24 applications so that you and others can easily read and understand the code.

Good coding conventions result in precise, readable and unambiguous source code that is consistent
with other language conventions and as intuitive as possible.

This set of coding conventions should define the minimum requirements necessary to accomplish the
purposes discussed above, leaving the programmer free to create the programs logic and functional
flow.

The object is to make the program easy to read and understand without cramping the programmer’s
natural creativity with excessive constraints and arbitrary restrictions.

To this end, the conventions suggested in this chapter are brief and suggestive. They do not cover
every eventuality, not do they specify every type of informational comment that could be valuable.


There are by the very nature of a product that has been developed over many years examples of code
that does not conform to the standards required, however all new code should follows the standards
laid out in this document. Where feasible when amending programs that do not comply with the
standards efforts should be made to standardise the program.

### Program Structure............................................................................................................................

ï

ï

ï

ï

```
All routines in T24 are called subroutines. Routines cannot be written in such a way that they are
executed directly from UniVerse or jSHELL.
TEMPLATE programs should be less than 2000 lines. New template programs should contain
very little code, all code should be called from the subroutines defined in the template e.g.
FIELD.DEFINITIONS, CHECK.FIELDS & CROSSVAL.
Subroutines should be less than 600 lines. Ideally the code should be broken down into internal
subroutines that can be viewed in its entirety on one screen (i.e. 80 character wide by 23 lines deep).
Do not write TOP DOWN code. Each routine should have one main controlling section with the
detailed code written as subroutines. Do not assume field 1 will be input before field 2; remember
client versions.
```
### ï ï ï ï ï ▪ ï ï ï ï ï ï ï ï ï ï

```
All code should be structured in a modular fashion and broken into small units/paragraphs (less than
100 lines) and each unit should have a single entry and exit point.
Avoid deeply nested IF's and large case constructs. If an IF construct exceeds 20 lines then use a
GOSUB - nothing is harder to follow in a program than an IF that starts on page 1 and ends on page
21.
Labels, Variables and Routines should not use the same names.
Labels and variables should have meaningful names. Numeric labels should not be used.
Do not use multi-statement lines:
E.g. FOR X = 1 TO 10 ; G.TOTAL += S.TOTAL<1,X> ; NEXT X.
Code should not be commented out - remove it.
Do not use STOP, ABORT or RETURN TO.
Do not use GOTO unless it is to exit a unit (or is used to retry the read of a locked record).
File variable names must be F.filename (Where file name is the EXACT name of the file e.g.
F.ACCOUNT); similarly record variables should be R.filename.
Fields must never be referenced by their field number (except in conversion routines). You must use
the field names supplied in the standard inserts.
Avoid using FOR...NEXT loops, use the more efficient LOOP...REMOVE syntax.
Do not cut and paste code, use an internal subroutine/paragraph for code that is very similar or used
several times. When maintaining/enhancing older programs with duplicated code like this in the area
being modified, re-write this section to remove the duplication. This will make future maintenance and
enhancement easier.
All subroutines, both the subroutine itself and internal subroutines, should return from a single exit
point.
Do not pass common variables as arguments to subroutines, e.g. ETEXT should only used as the
error value returned from F.READ. The use of common variables in this way can lead to unexpected
errors.
When calling API interfaces or user defined subroutines do not use the program as the flag as this is
replaced by a direct memory address for the routine once called, for example the following will fail if
```

```
executed a second time as USER.ROUTINE will be memory address not a string. Additionally the API
should be checked to ensure that the call will not fail, using the standard routine
CHECK.ROUTINE.EXIST. This check should be performed once and once only as the check takes
some time to execute, especially in jBASE.
```
### IF USER.ROUTINE THEN

### CALL @USER.ROUTINE

### END

Should be replaced with a separate initialisation and call:

* in program initialisation section
USER.ROUTINE.EXISTS = (USER.ROUTINE NE ‘’)
IF USER.ROUTINE.EXISTS THEN

* check API is compiled, if not then don’t call it

```
COMPILED.OR.NOT = 0 ; RETURN.INFO = ‘’
CALL CHECK.ROUTINE.EXIST(USER.ROUTINE,COMPILED.OR.NOT,RETURN.INFO)
IF COMPILED.OR.NOT = 0 THEN
USER.ROUTINE.EXISTS = 0
END
END
```
* in main process section
IF USER.ROUTINE.EXISTS THEN
CALL @USER.ROUTINE
END

ï Routines should be structured thus:

*
SUBROUTINE name(arg1,arg2)
*==================================================================
* Description of the subroutine and details of the passed and
* returned arguments.
*
*==================================================================
* Details of all modifications in the format:


#### *

* dd/mm/yy - Gbpifnumber
* Details of change

* dd/mm/yy - Gbpifnumber
* Details of change

*==================================================================
$INSERT I_COMMON
$INSERT I_EQUATE
all other inserts
*
*==================================================================
* Main controlling section
*
GOSUB INITIALISATION
GOSUB MAIN.PROCESS
*
RETURN
*
*==================================================================
* Subroutines
*
INITIALISATION:

### * file opening, variable set up

#### RETURN

#### MAIN.PROCESS:

### * main subroutine processing

#### RETURN

#### *==================================================================

#### END

## Comments in Programs.......................................................................................................................

ï DO NOT comment out existing code DELETE it.


```
DO NOT use asterisks (*) to create coding breaks, either use the “*---------------“ to break up sections
or use blank lines to make code more readable.
```
ï

ï

ï

```
The first line of the program should be a comment line; the second line should be the SUBROUTINE
(or PROGRAM) statement. The next few lines of the program should be a brief description of what
the program does.
All called arguments and common variables used should be documented in the called routine.
Specify which are inward and which are outward.
```
*
SUBROUTINE TEST.PROGRAM(COMPANY, RECON.DATE)
*--------------------------------------------------------------------------------
* This subroutine creates reconciliation records for Depositories with Security
* holdings.
*--------------------------------------------------------------------------------
* Incoming Variables
* COMPANY - Company to be reconciled
* RECON.DATE - Reconciliation Date
* R.NEW() - Current Reconciliation Record
* Outgoing Variables
* RECON.DATE - The date the next reconciliation is due.
*--------------------------------------------------------------------------------

ï Update the modifications section with the changes you have made, include the date, the full CD
number, CD title & how the CD changes the program being modified.

* M O D I F I C A T I O N S
*-------------------------------------------------------------------------------
* DD/MM/YY – CD.NUMBER – Description of CD
* Description of CD
*
* 01/04/02 – GLOBUS_EN_10000345 – EOD routine to run multi-company
* Currently EOD only creates records for main company (BNK). Modify
* code to create records in each company
*-------------------------------------------------------------------------------

ï

ï

```
Put the CD reference on the end of the code. Use S to indicate Start of change & E to indicate End of
change.
If the change only affects one line of code then use S/E.
```
GOSUB SELECT.DEPOSITORIES ; * EN_10000345 S/E


GOSUB PROCESS.DEPOSITORIES ; * EN_10000345 S/E

ï

ï

ï

```
Use the “*-----------------------------“ to separate subroutines so that it is easier for other people to
read the code.
Put the CD number on the 1 st label and the final RETURN so that other people can see when the
subroutine was added.
Use the first line after the label to describe what this routine does.
```
*-------------------------------------------------------------------------------
SELECT.DEPOSITORIES: ; * EN_10000345 S
* This routine select all Depositories which are due to be reconciled as part of
* EOD.

Select the depositories

RETURN ; * EN_10000345 E

*-------------------------------------------------------------------------------
PROCESS.DEPOSITORIES: ; * EN_10000345 S
* This routine processes all the depositories & creates Swift messages.

Process the depositories

RETURN ; * EN_10000345 E
*-------------------------------------------------------------------------------
END

Every internal subroutine/paragraph must begin with comments explaining the purpose of that section
of code. Again this should include a description of the values supplied and returned the same as the
main routine.

## Naming Conventions............................................................................................................................

Use I_RULES in GLOBUS.BP to learn more about the common variables used in T24.

### Constants and Variables..................................................................................................................

There are three basic levels of variables in T24 programs, Global, Product and Subroutine level.


### Global Variables

Global variables are defined in I_COMMON. This insert is included in every T24 program and
therefore this common block is available to all programs. The prefix of C$ has been adopted for global
variables, however there are many variables in I_COMMON that were defined before this standard
was adopted and consequently do not use this prefix.

Extreme care should be taken if you change a global variable in your program.

### Product Level Variables

Product level variables are defined in the product level common block e.g. I_RP.COMMON and are
available to all subroutines that include that common block. Typically all the subroutines in a product
level variable are included in the common block. The prefix should be XX$ where XX is the product
code, e.g. RP$ for Repo.

### Subroutine Level Variables

These variables are only used in the subroutine in which they are defined. They have no prefix and
can only be passed to another subroutine as an argument in the CALL statement.

Always use meaningful variable names, variable names such as X are difficult to read and convey no
information to their use.

### Variable Prefixes............................................................................................................................

```
Level Defined in Prefix Example
Global I_COMMON C$ C$EB.PHANTOM.ID
Product Level I_XX.COMMON
e.g. I_RP.COMMON
```
#### XX$

```
e.g. RP$
```
#### RP$REPO.TYPE

```
Subroutine
level
```
```
The subroutine None R.ACCOUNT
```
### Subroutine Names and Variables..................................................................................................

Subroutine names and variable names should be in upper case and should be as long as necessary
to describe their purpose. However subroutine names are limited to 35 characters. In addition
subroutine names should begin with the product prefix and then describe the routine, e.g.
RP.CHECK.FIELDS.

Labels and variables should have meaningful names; numeric labels should not be used.


For frequently used or long term, standard abbreviations are recommended to help keep name lengths
reasonable. In general variable names greater than 32 characters can be difficult to read. If the
subroutine name exceeds 35 characters then where possible the application name should be retained
and the remaining abbreviated, e.g. XX.application.FIELD.DEFINITIONS should be abbreviated to
XX.application.FIELD.DEFS.

Subroutine names should not include the $ character. This is incompatible with Oracle™, the
underscore _ character should also not be used as this is incompatible with lower revisions of
UniVerse™.

Subroutine names cannot be named with an extension of B (i.e. SC.CALC.YIELD.B). The extension b
is a reserved extension for c code and case insensitive systems such as Windows and iSeries
machines treat B the same as b. To ensure that no problems are encountered, it is best to avoid using
program names that end with ‘extensions’ that may be interpreted by the underlying system, i.e.
Windows extensions .doc, .xls, .txt, Language extensions .c, .C, .cpp, .jar, .java, .class.

### Standard Variables.........................................................................................................................

### Files and records

```
Example
File Variable F.filename F.ACCOUNT
File name FN.filename FN.ACCOUNT
Record variable R.filename R.ACCOUNT
```
Where filename is the exact name of the file. Filename variables should only be used when required,
normally a constant should be used e.g. CALL OPF(‘F.ACCOUNT’,F.ACCOUNT).

### Standard Abbreviations..................................................................................................................

When using abbreviations make sure they are consistent throughout the entire application. Randomly
switching between ACCR.INT and ACCRUED.INTEREST within a subroutine will lead to unnecessary
confusion.

### Field Names and Numbers............................................................................................................

Fields must never be reference by their field number, except in conversion subroutines. You should
always use the field name as specified in the standard inserts.

### Standard Field Names

To standardise the way in which the T24 database is structured, certain types of fields have a
standard definition that should be followed.


```
Field Type Field name to be used
ACCOUNT field ACCOUNT.NO
CUSTOMER field CUSTOMER.NO
CURRENCY field CURRENCY
Long Description DESCRIPTION
Short Description SHORT.DESC
```
## Commons and Inserts........................................................................................................................

ï ï ï ï ï ï ï ï
All routines MUST have I_COMMON and I_EQUATE inserted at the start of the program.
All common blocks must be specified in an insert (they must not be coded directly into a routine). It is
much easier to maintain an insert.
All common variables should be prefixed by C$... so that they are readily identifiable in the routine.
Field names must be stored in their own insert as created by FILE.LAYOUT.
Code must not be written in inserts. Write a called subroutine instead.
Always add ‘reserved’ variables to common blocks as this avoids common mismatches when adding
new variables.
All common blocks must be ‘named’ commons.
Patches may contain new or changed inserts. When Insert files are released through patches, they
reside in PATCH.BP directory. If any local developments use these insert files then copy them from
PATCH.BP to GLOBUS.BP directory and recompile any associated programs.

## Standard Subroutines........................................................................................................................

The following routines MUST be used when performing the following operations:

Operation Routines
Read, writes etc. F.READ, F.WRITE ...
File opens OPF
Screen input DO NOT DO THIS
Screen messages REM
DISPLAY.MESSAGE
Screen header UPDATE.HEADER
Screen printing DO NOT DO THIS
Fatal errors FATAL.ERROR
Report writing PRINTER.ON
PRINTER.OFF
PRINTER.CLOSE


Displaying enquiries ENQ.DISPLAY
Selects EB.READLIST
Amount formatting EB.ROUND.AMOUNT
Redisplay fields REFRESH.FIELD
Error messages ERR
Field Display REFRESH.FIELD

## GUI/Desktop/Browser/STP/OFS Compatibility..................................................................................

Due to the highly structured nature of the T24 application interface there is little difference when
programming for Classic or GUI. However the GUI is standard client server architecture that relies on
structured messages for its communication, hence it cannot respond to direct ‘screen’ input and output
commands. Straight through processing (STP) utilises OFS to generate transactions without user
intervention.

OFS and Browser are completely stateless, any ‘conversation’ will stop them working. Direct
input through TXTINP or REM should not be used.

You must use the routines DISPLAY.MESSAGE and UPDATE.HEADER otherwise your code will not
work with the T24 Graphical User Interface. Commands such as INPUT, PRINT and CRT should
never be used in a routine / program.

PRINT and CRT statements will simply display nothing in the GUI, whilst the INPUT statement will
have severe implications and may cause the session to hang and/or terminate abnormally.

You should never use the INPUT.BUFFER (used as a keyboard type ahead) variable for defaulting
data or navigation commands e.g. moving to a new field, expanding a multi-value etc. INPUT.BUFFER
cannot be interpreted by the GUI. Use the standard mechanisms of T.SEQU, REFRESH.FIELD and
REBUILD.SCREEN to refresh the screen, although the latter should be used sparingly as it means
that all field definitions and all data are resent to the GUI.

There are ‘standard’ methods for determining whether an application or subroutine is running in any
specified environment:

ï
ï
ï

```
For OFS the common variable GTSACTIVE will be set.
For GUI the common variable TTYPE will contain the text GUI.
For Browser the common variable GTSACTIVE will be set.
```
Therefore if an application is to execute any code specific to OFS then the relevant call can be made if
GTSACTIVE is set as follows:


#### IF GTSACTIVE THEN

```
* Do OFS specific processing
END
```
Similarly functionality only applicable to the GUI interface can be executed as follows:

```
IF INDEX(TTYPE,”GUI”,1) THEN
* do GUI functions
END
```
Browser can be identified as follows:

```
IF OFS$SOURCE.REC<OFS.SRC.SOURCE.TYPE> = 'SESSION' THEN
* do Browser functions
END
```
### jBASE compatibility issues.............................................................................................................

In order to keep T24 compatible with the jBASE platform there are certain restrictions that will apply to
code development within T24. These have been listed below:

### Keywords used as Variables..........................................................................................................

The major change for the T24 programs is the restriction to the use of keywords as variables e.g.
FUNCTION used as a variable. Whilst UniVerse allows this, the jBASE compiler does not allow this –
see the list of keywords below that must not be used as variables.

ABORT ABS ACOS ADDS
ALPHA AND ANDS APPEND
APPENDING ARG ASCII ASIN
ASSIGNED AT ATAN ATKEY
ATVAR BEFORE BEGIN BFUNC
BITAND BITCHANGE BITCHECK BITLOAD
BITNOT BITOR BITRESET BITSET
BITXOR BLOB BREAK BY
CALL CALLC CALLJ CAPTURING
CASE CATS CE CFUNC
CHAIN CHANGE CHAR CHARS
CHDIR CHECKSUM CLEAR CLEARCOMMON
CLEARDATA CLEARFILE CLEARSELECT CLOSE


CLOSESEQ COL1 COL2 COLLECTDATA
COMMON COMPARE CONTINUE CONVERT
COS COUNT CRC CRT
CTYPE DATA DATE DCOUNT
DE DEBUG DECLARE DECRYPT
DEFB DEFC DEFCPP DEFFUN
DEL DELETE DELETELIST DELETESEQ
DICT DIM DIR DISPLAY
DIVS DO DOWNCASE DQUOTE
DTX EBCDIC ECHO EDYN
ELSE ENCRYPT END ENTER
ENVFUNC EOL EQ ERROR
ERRTEXT EXEC EXECUTE EXISTING
EXIT EXP EXTRACT FADD
FCMP FDIV FFIX FFLT
FIELD FIELDS FILELOCK FIND
FINDSTR FLOAT FMT FMUL
FOLD FOOTING FOR FORMLIST
FROM FSUB FUNCTION GE
GES GET GETCWD GETENV
GETLIST GETX GO GOSUB
GOTO GROUP GROUPSTORE GT
HEADING ICONV IF IN
INDEX INDICES INMAT INPUT
INPUTCLEAR INPUTERR INPUTNULL INPUTTRAP
INS INSERT INT IOCTL
ITYPE KEY LE LEN
LN LOCATE LOCK LOCKED
LOC_SDYN LOOP LOWCASE LOWER
LP LT MAT MATBUILD
MATCHES MATCHFIELD MATPARSE MATREAD
MATREADU MATVAR MATWRITE MATWRITEU
MAXIMUM ME MINIMUM MM
MOD MSG MSLEEP MULS
NE NEG NEGS NEXT
NOT NULL NUM OBJEXCALLBACK
OCONV OFF ON ONGOSUB
ONGOTO OPEN OPENDEV OPENINDEX


OPENPATH OPENSEQ OPENSER OR
ORS OUT PAGE PASSDATA
PASSLIST PAUSE PE PERFORM
PERROR POSCUR PP PRECISION
PRINT PRINTER PRINTERR PROCREAD
PROCWRITE PROGRAM PROMPT PUTENV
PWR QUOTE RAISE READ
READLIST READNEXT READONLY READPREV
READSEQ READT READTX READU
READV READVU READX READXU
RECORDLOCKE RECORDLOCKU REGEXP RELEASE
REM REMOVE REPEAT REPLACE
RETURN REUSE REWIND RND
RTNDATA RTNLIST SADD SCMP
SDIV SDYN SECTION SELECT
SELECTE SELECTINDEX SELECTINFO SEND
SENDX SENTENCE SEQ SETTING
SIN SLEEP SMUL SORT
SOUNDEX SPACE SPLICE SPOOLER
SQL SQRT SQUOTE SSUB
STATIC STATUS STEP STOP
STR STRING SUBR SUBROUTINE
SUBS SUBSTRINGS SUM SUMMATION
SWAP SYNC SYSTEM TA
TABLE TAN TE THEN
TIME TIMEDATE TO TRANS
TRANSABORT TRANSEND TRANSQUERY TRANSTART
TRIM TRIMB TRIMF UNASSIGNED
UNFILTERED UNLOCK UNTIL UPCASE
USING VAR VARCHAR WAITING
WAKE WEOF WEOFSEQ WHILE
WITH WRITE WRITEBLK WRITELIST
WRITEP WRITEPU WRITESEQ WRITESEQF
WRITET WRITETX WRITEU WRITEV
WRITEVU WRITEX WRITEXU XTD

See [http://www.jbase.com/](http://www.jbase.com/) for an up to date list.


### FUNCTION & DISPLAY.................................................................................................................

These keywords are in I_COMMON and of course in every TEMPLATE program. They have been
changed to be V$FUNCTION and V$DISPLAY both in common and in all the code.

### Ambiguous THEN & ELSE Statements..........................................................................................

The constructions of THEN and ELSE clauses can be very complicated and the two compilers can
treat ambiguous statements differently, for example:

IF condition THEN READ record FROM F.FILE, ID THEN ID.OK = 1
END ELSE
* Do something else
END

Should the ELSE go with the READ or the IF?

Basically this is poor coding technique and instances like this have been re-written so that they are
both readable and non-ambiguous, hence this should become:

IF condition THEN
READ record FROM F.FILE, ID THEN
ID.OK = 1
END
END ELSE
* Do something else
END

### CHAR, CHARS, SEQ & SEQS......................................................................................................

The use of these function calls is supported in jBASE but they cause an incompatibility issue when
running in an EBCDIC environment (i.e. the IBM s390). In order to achieve jBASE/s390 compatibility
these function calls will be replaced by T24 functions viz. CHARX(), CHARSX(), SEQX() and SEQSX().

C$CHARX() is a dimensioned array, populated in OVERLAY.EX, which will ALWAYS return the ASCII
character of the number requested. If running in an EBCDIC environment the EBCDIC characters will
be re-ordered in C$CHARX(), hence CHARX(10) will always be a linefeed.

CHARX() is a function, defined in I_COMMON, that will return the character at the position requested
from the C$CHARX() array. Hence CHARX() will always use the ASCII table for its interpretation even
when running in an EBCDIC environment.


CHARSX() is similarly a function defined in I_COMMON that works off a list as opposed to a single
value.

SEQX() is a function, defined in I_COMMON that will return the index position in C$CHARX() of the
character supplied. Hence SEQX() will always give you the ASCII code for a character, even when
running in an EBCDIC environment.

SEQSX() is similarly a function defined in I_COMMON that works off a list as opposed to a single
value.

### SUBROUTINE <name>..................................................................................................................

When coding a subroutine it must be ensured that the <name> portion code is identical to the source
code name. This is required to ensure that in jBASE the subroutine gets built with the name with which
it is finally being called in the T24 programs.

jBASE compiles programs to executables and libraries. The executables and libraries are stored in lib
and bin respectively with the name as used in the routine SUBROUTINE <name> or PROGRAM
<name>.

For example, if the program is called as E.GET.ACC.DET, but in the program it is declared as
SUBROUTINE E.GET.ACC.DET.TEST.

The routine will be catalogued as E.GET.ACC.DET.TEST and not as E.GET.ACC.DET. Hence the
routine will be not be called correctly and you will encounter a run-time error.

### Choice between ‘PROGRAM’ & ‘SUBROUTINE’..........................................................................

Most programs in T24 must be coded to be ‘SUBROUTINE’. In case it is required to call a program
from the UniVerse/jBASE prompt or call the program using an EXECUTE statement, then program
must be coded as a ‘PROGRAM’. In case the program has been coded as ‘PROGRAM’ the statement
used to exit the program must be coded as ‘STOP’ and not ‘RETURN’ since ‘RETURN’ is associated
with a ‘SUBROUTINE’ in jBASE.

### RUNNING.IN.JBASE......................................................................................................................

A new variable ‘RUNNING.IN.JBASE’ has been introduced in I_COMMON. This variable is initialised
in OVERLAY.EX to a value of 1 if T24 is being run in the jBASE environment. Otherwise the variable
is set to 0.

RUNNING.IN.JBASE can be used to EXECUTE jBASE specific programs.

e.g.


IF NOT(RUNNING.IN.JBASE) THEN ; * Do UniVerse specific initialisation
GOSUB REBUILD.GLOBUS.ACCOUNT ; * Recreate VOC/DVOC entries
GOSUB CHECK.REV.6 ; * For EB.READLIST

### END

REBUILD.GLOBUS.ACCOUNT & CHECK.REV.6 are UniVerse specific processes and need not be
run under jBASE.

### WRITE ON ERROR or DELETE ON ERROR................................................................................

In case a programmer needs to bypass T24 subroutines to perform delete (F.DELETE) & write
(F.WRITE), the syntax in these statements must avoid the ELSE & THEN verbs and instead make use
of only the ON ERROR verb.

### Dynamic Array Usage....................................................................................................................

Dynamic arrays must always be used with a single ‘<’ & a single ‘>’ character. Any other use of
dynamic arrays is illegal in jBASE.

Please be aware that when using dynamic arrays that they become more and more inefficient to store
data when the number of values/multi-values becomes large. Even at around 100 the processing will
noticeably degrade.

### Dimensioned array usage..............................................................................................................

Dimensioned arrays are defined as single or multi-dimensioned array. The array should be used in
same way as it is dimensioned. For example, do not use a multi-dimensioned array as a single
dimensioned or vice-versa.

IF R.NEW(AC.SUS.CURRENCY) = "" THEN ... Which is single dimensional.

The same arrays as Multi-dimensioned:

R.NEW(AC.SUS.CR2.TAX.AMT,1) = YTAX.AMT ...

### Keywords Usage............................................................................................................................

All keywords used must always be coded in capital letters.

e.g.

print ‘A message’


is invalid and must be coded as

PRINT ‘A message’

### EQU LIT Usage..............................................................................................................................

The use of EQU LIT can become ambiguous.

### EQU VM TO @VM

#### EQU A.VAR LIT ‘CUST’:VM:’ACCOUNT’

The second line of code is ambiguous and the pre-compiler in jBASE will not convert the VM to @VM
thereby giving unexpected results. The code should be re-written as:

EQU VM TO @VM
EQU A.VAR ‘CUST’:VM:’ACCOUNT’

### EQU Usage....................................................................................................................................

jBASE will allow the EQU statement to be used more than once for the same variable. E.g.

EQU VAR1 TO ‘abc’
EQU VAR1 TO ‘def’

Care must therefore be taken to ensure that such mistakes are not made, as the jBASE compiler will
not report these errors.

### Warnings in jBASE.........................................................................................................................

UniVerse does not give warnings when a dimensioned variable is defined but not used, but jBASE
gives a warning when the dimensioned variable is defined but not used.

E.g.
DIM ABC(100)
DEF = 10
PRINT DEF
END


In this case the variable ABC is defined but not used. Hence it gives a warning. This does not cause
any harm and hence can be ignored. However, it is recommended that the unwanted code be
removed.

It should be noted that the setting of the environment variable JBASE_WARNLEVEL in jBASE can
suppress the appearance of run time error messages. See [http://www.jbase.com/](http://www.jbase.com/) for more details.

### UV Special routines........................................................................................................................

Certain UV routines beginning with ‘!’ (e.g. !MINIMUM, !MAXIMUM, etc.) will not be supported in
jBASE.

Since !HUSHIT(), !SLEEP$() are commonly used, these two routines are supported in jBASE, but it is
recommended that these programs are not used and replaced by HUSH ON/OFF and SLEEP.

### LOCATE statement........................................................................................................................

The following single line syntax of LOCATE will not work correctly in UniVerse and jBASE.

LOCATE COMI IN YR.LOCTAB<EB.LTA.VETTING.TABLE,1> SETTING YLOC.LOOP
ELSE ETEXT = "NOT DEFINED IN TABLE" ; RETURN

The correct Syntax is

LOCATE COMI IN YR.LOCTAB<EB.LTA.VETTING.TABLE,1> SETTING YLOC.LOOP ELSE
ETEXT = "NOT DEFINED IN TABLE"
END

Locate () will not work the same way in jBASE. Hence do not use LOCATE(). Always use the LOCATE
statement.

### ON GOSUB/ON GOTO..................................................................................................................

In UniVerse, if you use the “ON x GOSUB” command with x outside of the range, you do not get an
error; in jBASE you do:

FOR X = -1 TO 6
ON X GOSUB A,B,C,D
NEXT X

In UniVerse:
If X < 1 then GOSUB A is invoked


If X > 4 then GOSUB D is invoked

In jBASE:
If X < 1 then the following error message is produced:
Branch value of computed GOTO/GOSUB out of range
Trap from an error message, error message name = COMPUTED_LESS

If X > 4 then the following error message is produced:
Branch value of computed GOTO/GOSUB out of range
Trap from an error message, error message name = COMPUTED_MORE

The code should be amended to use a CASE statement, this will aid readability as well as functionality.

## Toolbars in Browser...........................................................................................................................

The creation of Toolbars in Browser is done using two tables. BROWSER.TOOLS, which defines the
buttons that you wish to use, and BROWSER.TOOLBAR, which defines a toolbar as a grouping of
individual buttons. There are a number of subroutines to be called to build the toolbars.

### Defining the toolbars......................................................................................................................

### BROWSER.TOOLS

This table defines the buttons to be used in any toolbar. Each button is described by a number of
fields in the table:

ï TOOLTIP: A language field that defines the tooltip to be displayed on rollover of the button.
ï

ï

ï
ï

ï

```
TYPE: The type of button.
```
### ▪ ACTION: This commits the current deal and passes the value of TARGET back into T24 in the

```
GTS.COMMON common OFS$TOOLBAR.TARGET.
```
### ▪ DO.DEAL: This runs the deal specified in TARGET in the current window. This should not be

```
used on an open contract.
```
### ▪ DO.API: This runs an API call.

```
TEXT: A language field, which contains the text to de displayed on the button. Can be used in
conjunction with the IMAGE field. Either the IMAGE or the TEXT field must be set (or both).
ATTRIBUTES: Currently not used.
IMAGE: the filename of an image to be used in displaying the button. The defined image must be
placed in the toolbar image directory of the web client and follow the sizing and colouring rules for
the used skin. IMAGE can be used in conjunction with the TEXT field. Either the IMAGE or the
TEXT field must be set (or both).
TARGET: This is the additional data to be sent to T24 with the commit. The contents of Target will
be set in the OFS$TOOLBAR.TARGET common available from the I_GTS.COMMON insert.
```

ï ENABLED: This defines whether or not the button is enabled.
ï
ï

ï

ï

```
SHORTCUT.KEY: This is the shortcut key for the tool.
FUNCTION: This is the function that will be applied if the tool applies a commit to this contract.
```
### BROWSER.TOOLBAR

This table defines the toolbar. Each toolbar is made up of a multi value of tools:

```
TOOL.ID: Part of a linked multi value with ATTRIBUTES. This field must have the key to a valid
record on BROWSER.TOOLS.
TOOLBAR.TEXT: Text to be displayed with a toolbar.
```
### Building the toolbars in your application.........................................................................................

To build the toolbars in your application, use the following API:

EB.ADD.TOOLBAR (TOOLBAR.ID, TOOLBAR.LOCATION)

This routine is passed the key to a record on the BROWSER.TOOLBAR table. This loads the toolbar
into memory. If the toolbar is already in memory then it does nothing. If the Toolbar does not exist on
the BROWSER.TOOLBAR file then it creates a blank toolbar. If a value is sent in the second field
value of TOOLBAR.ID then it is used to set the Text for the toolbar or override the text from the
BROWSER.TOOLBAR file. The second parameter is the location at which the tool will be displayed.

HEADER: This displays the toolbar at the top of the Contract below the main function toolbar
CONTEXT.TOOLBAR: This displays the toolbar upon commit.

EB.ADD.TOOL (TOOLBAR.ID, TOOL.ID)

This routine is passed the key of a toolbar already in memory and the key of a record on the
BROWSER.TOOLS table to be added to the toolbar in memory. If the tool is already on the toolbar in
memory then it does nothing. Adding a tool to a toolbar in memory will not amend the record on the
BROWSER.TOOLBAR file. Instead of passing the key to a tool a BROWSER.TOOLBAR record can
be manually built and passed in place of the TOOLBAR.ID.

EB.CHANGE.TOOL (TOOLBAR, TOOL, FIELD, NEW.VALUE)

This routine is passed the key of a toolbar already in memory and the key of a tool that is currently on
that toolbar in memory. It is also passed a field number and the new value to set that field. For the field
number, equates in the BROWSER.TOOLS insert should be used (e.g. BRTL.TEXT or
BRTL.ENABLED). IF the toolbar is not in memory or the Tool is not on the toolbar that is in the
memory then this routine will do nothing.


### Handling Context Workflow............................................................................................................

When trying to run a new task in T24 or giving the user an option of new tasks to run based on the
current context, there are two functions that should be called:

EB.SET.NEXT.TASK(NEXT.TASK)

This sets the value of the next task to be run. The NEXT.TASK should be passed in like a T24
command line, e.g. “ACCOUNT I DBL”. This should only be set after a commit.

EB.CREATE.CONTEXT.WORKFLOW(DISPLAY.TEXT, INPUT.OPTIONS, OPTION.COMMANDS)

This subroutine is passed the options to be given to the user upon committing a deal and will then run
an action depending on the choice. The input can be in two ways. The first is to set the Display for the
Option in DISPLAY.TEXT. Then the captions for the different options should be set in a dynamic array
delimited by field markers in the INPUT.OPTIONS parameter. The corresponding actions to run
should be in a correlating dynamic array in OPTION.COMMANDS. The format of these commands
should be from the T24 command line, e.g.: “ACCOUNT I DBL”. Alternatively if you are running in
Browser the key to a toolbar can just be passed in the first parameter. The actions on the tools on the
toolbar should be DO.DEAL.

## Close of Business Routines...............................................................................................................

### BATCH Records.............................................................................................................................

All new BATCH records must also have an equivalent record in the BATCH.NEW.COMPANY
application.

### Code Requirements.......................................................................................................................

ï ï ï ï ï ï
All new batch processes should be written to use multi-threading.
Close of Business routines must be structured according to the Close of Business routines section
in the Development guide.
The same programming standards as for online routines apply and additionally:
o If a routine needs to know that it has been called during the COB procedure the flag
RUNNING.UNDER.BATCH must be tested. Do not test the SPF status, this will be set as
soon as the Close of Business has been initiated, hence the routine will not know if it has
been invoked from the ‘action line’ or run as part of the batch.
Do not call template programs from the batch. Isolate the functionality you require into a
subroutine and call the subroutine from the Close of Business and the template program.
Never prompt during the Close of Business. Use the CRT statement to record progress of the job
(take care when large volumes can be encountered).
Do not use HUSH or !HUSHIT, the output from ‘commands’ is very useful when analysing an COB
failure.


ï

ï

ï

```
Always use FATAL.ERROR to terminate your batch job when an error condition occurs. Never use
STOP.
The FATAL.ERROR shall be called with the proper TEXT set such that the error logged in
EB.EOD.ERROR is helpful for further analysis.
End of day reports shall be attached to the EB.PRINT either as routines or repgens or enquiries.
```
### Summary of Standard Multi - Thread process...............................................................................

It is MANDATORY to write multi threaded batch jobs so that there is minimal impact on the
performance and we optimally use the processing capabilities of the hardware. Multi-threading of
routines is mandatory to ensure that transaction management is provided by the system.

Main Process
Name: xxxx(list_record_id)

xxxx must be the name defined in PGM.FILE and the name used in the BATCH record, the field
BATCH.JOB in the PGM.FILE for a standard multi-thread process should be
@BATCH.JOB.CONTROL. If the field is left null, then the system defaults it to
@BATCH.JOB.CONTROL.

list_record_id is the key extracted from the list record which is keyed on sequence.

This routine should be processing the single piece of transaction of the job thus ensuring better split
between different agents. The routine is invoked by the system with the transaction management
wrapped around it. Thus the routine should not be performing a heavy load and should avoid
Selects/Clearfiles.

List File
Name: xxxx.LIST

This mandatory file is used to drive the multi-threaded processing, the records in this file are built by
the SELECT routine. Not required from G13.2, a standard list file in used.

Load Process
Name: xxxx.LOAD

This mandatory process is required to set up the common area used by the main process. Typically a
local common will be created for each main process. This routine is invoked once per agent and
should avoid any locks and any writes to database.

Select Process
Name: xxxx.SELECT


Mandatory process to build the LIST file that the main processes will handle. Called after the LOAD
routine. The list file must be built by calling The BATCH.BUILD.LIST (ListParemeters, IdList):

ListParameters<1> Name of list file – should be null for new applications.
ListParameters<2> Extract File Name a file used to hold ids. The work file list will be built by a
simple copy from this file.
ListParameters<3> Extract Selection – a list of selection criteria to be supplied to select and build
from the extract file. The command can supply SELECT or SSELECT if the
ordering is important.
ListParameters<4> The number of record ids written to a work list record. The system Default is 1,
but where large volumes are expected this should be increased to a larger
number to reduce the overhead of building the work file. Be aware of the
performance implications of increasing this size, since all ids in the list will be
processed as a single transaction and will hold record locks for this duration.
IdList A list of ids prepared by the SELECT program used to build the list file

The list file is allotted dynamically based on the pool available. The select routine is invoked per job.
But in case of jobs where the requirement is to perform different operations in sequence with every
operation having an ability to run in parallel, the CONTROL.LIST The CONTROL.LIST common
variable can be populated the select routine for the first time and the system invokes the SELECT
routine for the n number of times and thus phasing out different stages of the job within which every
stage can have parallel processing.

Post Process
Name: xxxx.POST

Optional process to handle any processing required after the list file and all multi-threading has
finished. This process must be defined in BATCH.

## Template Programs...........................................................................................................................

ï
ï
ï
ï

```
Every file created must have an associated template program.
Use the correct template program for the file type.
Never modify the template control code.
The basic minimum for a new application will be the application and an associated
FIELD.DEFINITIONS.
```
### TEMPLATE....................................................................................................................................

This is the standard template for a T24 application. In it will be calls to the other template programs
listed below,XX.FIELD.DEFINITIONS, XX.CHECK.FIELDS, XX.CROSSVAL, XX.OVERRIDE and
XX.ACCOUNTING. Apart from the call to XX.FIELD.DEFINITIONS the other calls will be commented
out.


You should not have to change any code within this template apart from uncommenting the calls to the
other template subroutines.

### XX.FIELD.DEFINITIONS................................................................................................................

This is the standard template for field definitions, called from the TEMPLATE. Add the application
fields as per the technical specification. Unless specifically noted the last two fields should be
XX.LOCAL.REF & XX.OVERRIDE.

Remember to add a block of RESERVED fields to allow for immediate enhancements without
resorting to conversion routines.

When setting CHECKFILE use a named variable, such as CHK.SECURITY.MASTER, which will be
defined in the INITIALISE subroutine as CHK.SECURITY.MASTER =
"SECURITY.MASTER":FM:SC.SCM.DESCRIPT:FM:"L", this will enable easier re-use should other
fields require the same application check.

This application should be named as application FIELD.DEFINITIONS, i.e.
SECURITY.MASTER.FIELD.DEFINITIONS. If any abbreviation is required then do not abbreviate the
application name.

### XX.CHECK.FIELDS.......................................................................................................................

This is the standard template for checking field input. Any checking required over and above the
CHECKFILE settings should be performed in this subroutine. Any errors should be defined as a record
in the application EB.ERROR, do not use text.

This routine will be called after data is entered in a field and the N array contains a C as the third
element.

Care should be taken when coding the check fields, as all the checks will be repeated during the cross
validation stage. It may be necessary to check for a change in the data.

### XX.CROSSVAL..............................................................................................................................

This is the standard template for cross validation (F5). This routine will be called when the T24 user
commits a record. This routine will automatically re-run the check fields subroutine for every field. As
per the check fields, any error messages should be defined as a record in the application EB.ERROR.

### XX.OVERRIDE...............................................................................................................................

This is the standard template for application override messages. It should be noted that accounting
override messages will automatically be generated by the accounting system and need not be coded
into the application. This also applies to Limits.


This program should consist only of application driven overrides. All override messages should be
defined as a record in the OVERRIDE application.

### XX.ACCOUNTING.........................................................................................................................

This is a template routine to set up the data required for a call to EB.ACCOUNTING. This routine may
require extensive modification to generate the required accounting entries.

### TEMPLATE.L.................................................................................................................................

This is the standard template for a Live file, i.e. there are no $NAU or $HIS file suffixes. This routine
has no subroutine calls to the other template routines and the field definitions are entered as an
internal subroutine. However the rules for defining CHECKFILE variables should still be applied.

### XX.SUBROUTINE..........................................................................................................................

This is a template for a T24 subroutine, this should be used when writing code that does not fall into
one of the above templates, for example if the same code is called by two applications this template
should be used as a basis for the subroutine.

### CONV.FILE.ROUTINE.TEMPLATE...............................................................................................

This is the template for the FILE.ROUTINE run as part of a conversion details. The template should
only require modifying in the subroutine PROCESS.FILE.

See the Template Programming chapter for further information.

## Performance Considerations.............................................................................................................

ï

ï
ï

ï
ï

```
Use the faster operators “:=“ “+=“ etc.
e.g. TOTAL.VAL += SUB.TOTAL instead of TOTAL.VAL = TOTAL.VAL + SUB.TOTAL.
Avoid large dynamic arrays (greater than 1000 bytes).
Always use “:=“ instead of <-1> when building a large dynamic array. There is little difference
when performed at FIELD level, but this is expensive on multi and sub values.
Construct case statements so that the most often used condition is at the top.
Do not perform counts in the controlling section of a loop:
e.g. FOR CNT = 1 to DCOUNT(array, FM) should be two statements:
NO.ITEMS = DCOUNT(array,FM)
FOR CNT = 1 to NO.ITEMS
The system will evaluate the DCOUNT for every pass of the FOR NEXT loop, which can be very
expensive with large arrays, where it only needs to be evaluated once.
```

ï ï ï ï ï ï ï ï ï ï ï ï ï
Do NOT use DBR to read single fields from a record as this reads the whole record, it is better to
read the entire record once and extract the values required. A typical subroutine will access more
than value from a record, and even if it does not then further enhancement will be easier if the
entire record is available.
Ensure that new files created have a sensible modulo. Do NOT release new file control records
with a modulo of 3 or 9731, try to work out a projected record size and base the size on a
database with a reasonable volume.
Make sure that operations are not needlessly repeated within a loop, for example avoid re-reading
the same parameter record every time a loop is executed.
Do NOT select files that are known to be likely to grow large in installations, use concat files or
other alternative methods of finding the records required. When developing new applications /
processes. If a process will be dependent upon selection of a file that will grow large, build an
alternative access method, e.g. a concatfile.

```
Example files include:
```
```
STMT.ENTRY
CATEG.ENTRY
RE.CONSOL.SPEC.ENTRY
LIMIT.TXNS
SC.POS.ASSET
```
```
Be very careful in the use of concat files. A poorly designed concat file can result in a
performance overhead when updated due to the large record size created and system locks if the
key is a poor choice. E.g. the concat file LMM.CURRENCY is a poor file since the key is likely to
be common with the majority of contracts, this has the effect of allowing only a single contract to
be entered at any one time for a given currency, and is likely to contain massive records (e.g. for
local currency). If a concat file is likely to contain more than 1000 ids in it a different structure /
process should be used.
Do not re-invent the wheel. Use standard system routines and functions where available, these
will have been optimised for performance.
Avoid unnecessary select statements; if a record key can be obtained using direct access, a select
is an unnecessary overhead. There have been examples where a file is selected with a specific
key, put into a select list, and then used to read the record.
Use SUM etc to add all multi-values in a field together. Do not use a loop to process each multi-
value separately.
```
## EB.COMPILE – On-Site development...............................................................................................

In G12.2.00, EB.COMPILE has been amended for jBASE users, to automatically set JBCDEV_BIN
and JBCDEV_LIB when cataloging programs. The following rules are applied:

If JBCDEV_BIN/LIB is currently set to globusbin/lib (the default):


If you are compiling from BP or GLOBUS.BP, globusbin/lib will be updated.
If you are compiling from any other BP, bin/lib will be updated.

If JBCDEV_BIN/LIB is set to anything other than globusbin/lib:

If you are compiling from BP or GLOBUS.BP (wherever you are), globusbin/lib will be updated.
If you are compiling from any other BP, the bin/lib specified in JBCDEV_BIN/LIB will be used.

Therefore, GLOBUS.BP and BP should only be used for T24 core programs, by Temenos. BP should
not be used for any on-site developed software, as globusbin and globuslib are overwritten by the T24
upgrade process. You should therefore adopt your own naming convention for your program
directories, e.g. TEST.BP, or ABC.BANK.BP.

EB.COMPILE should ALWAYS be used to compile T24 programs, it has been adapted to copy
$INSERT records to the source file and perform some rudimentary checks on the code.

## ERROR MESSAGE HANDLING.......................................................................................................

EB.ERROR application:

This table defines T24 error messages that are produced. This application was introduced in G12.1.

```
Figure 1 – EB Error Message Table
```
Field Definitions:

FIELD: KEY (ProductCode-AbbreviatedDescription) - Record key - Maximum 35 alphanumeric
characters

The key to the record that would be used to identify the Error message required. This field is
comprised of two parts:

Part 1: The PRODUCT code. E.g.: OF for Open Financial Service.


Part 2: An abbreviated description of the Error message.

E.g.: For the Error message “Mandatory for IB User” that is produced by the OFS.SOURCE
application. The OFS.SOURCE application appears in the OF Product class. An example key would
be: OF-MAND.IB.USER.

FIELD: ERROR.MESSAGE - Error message text - Maximum 50 characters. Alpha, numeric and
symbol input accepted

This multi-language field contains the message that will be displayed in the event of an application
triggering this error.

On selecting and validating a second multi-language field, a mirror record for the multi-language text
will be created in DYNAMIC.TEXT with this field as the key. Note: When multi-valuing language fields,
the fields appear in a pre-set order, so in order to use a set language you will need to have the
languages preceding it multi-valued as well.

### FIELD: ERROR.INFO - Error message definition – Maximum 50 characters

### long. Can accept alpha, numeric and symbol data.

This multi-language field is only visible in the Browser and has no presence in Classic. It contains an
explanation of the error in more detail.

Note: When Multi-valuing language fields, the fields appear in a pre-set order, so in order to use a set
language the language fields preceding it must be multi-valued as well.

### FIELD: ERROR.SOL – Error Solution – Maximum 50 characters long. Can accept

### alpha, numeric and symbol data.

This multi-language field contains solutions to the error message. This field is only visible in Globus
Browser and has no presence in Classic.

Note: When Multi-valuing language fields, the fields appear in a pre-set order, so in order to use a set
language the language fields preceding it must be multi-valued as well.

### FIELD: ALT.ERROR.CD – Alternative Error Code – Maximum 35 characters long.

### Can accept Alphanumeric input.

This field has been created to:

ï
ï

```
Stop duplication of same error messages in the same application.
Stop duplication of same error message in different applications.
```

ï Reduce maintenance of duplicated error messages in one, or more applications. Only the
“Alternative” Error record has to be updated. The ALT.ERROR.CD field acts as a link.

A new item must be created in Dimensions using DIM.NEW.ITEMS. The new EB.ERROR record
should then be populated and attached to the CD.

On entry of a valid Error code, the Description of the Error message is extracted from the Alternative
Error Code record and displayed in the Enrichment section of the ALT.ERROR.CD field.

When linking this Error record to an Alternative Error record, there are only two fields that need to be
defined; this field, and the RECORD.ID. Whenever this Error record is referenced by T24, the
Message, Information and Solution fields will be extracted from the Alternative Error record.

To prevent a potential hanging situation where one record references an alternative record, and the
alternative record references the original record, and so on...only the RECORD.ID of the original
record is reported. The Error message, Error Info and Error Solution fields are not reported.

### TRIGGERING AN ERROR MESSAGE..........................................................................................

The subroutine called ERR is invoked to present the Message to the user. To present the message
the following process needs to be followed:

1. Set the elements of COMMON Variable E to:

E<N> DESCRIPTION
1 Error Code
Will be replaced by the Error Message during the course of the processing e.g. OF-ALPHA.
2 Data to replace the & (if used) in element 1. Data is Value Marker – VM (char 253 )
separated.
3 Name of program / subroutine
4 Developers comment – free text field
5 XX.LL.ERROR.INFO - Error message definition
6 XX.LL.ERROR.SOL – Error message solution
7 Application name that triggered the error
8 ID to the record in F.EB.ERROR table

Key to above table:

Elements of the Dynamic Array to be set-up by Developer.
Optional.


2. Set COMMON Variables, AF, AV, AS (if required) with field, multi-value and sub-value positions

3.
Make the CALL to ERR. ERR will establish if the user is working in Globus Browser or Classic.

## Minimum Testing Requirements........................................................................................................

There are no rules that can cover all eventualities for testing, however there are a minimum number of
tests that should, but not always be carried out. For example if any new fields are added to an
application or the check fields or cross validation is changed then a simple test is to enter a new
transaction and immediately hit F5. Additionally if a change has been made to a batch process then a
full batch run should be done.

### jBASE Testing................................................................................................................................

When testing in jBASE it is mandatory to set the environment variable JBASE_WARNLEVEL to 4 prior
to running any tests. This will ensure that any errors are displayed. Other settings for this variable can
suppress error messages. See [http://www.jbase.com/](http://www.jbase.com/) for more details.

### Code coverage...............................................................................................................................

If a test has been written to either process or ignore a transaction based on a set of criteria, then a
minimum number of transactions will be set by the tests in the code. At least two transactions should
be entered to ensure code coverage, one should pass the test, the other should fail the test. Obviously
if there are many test criteria, then the number of transactions required to ensure code coverage will
multiply.


