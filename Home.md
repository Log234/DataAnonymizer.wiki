Welcome to the DataAnonymizer wiki!

This wiki contains documentation for the data anonymization software, developed for [Institute for Social Research](https://www.samfunnsforskning.no/english/).

## Guides
Here is an index of the various guides available:
1. [How to process data with DataAnonymizer](https://github.com/Log234/DataAnonymizer/wiki/How-to-process-data)
2. [How to install/update the program](https://github.com/Log234/DataAnonymizer/wiki/How-to-install-update-the-program)
3. [How to encrypt/decrypt the key file](https://github.com/Log234/DataAnonymizer/wiki/How-to-encrypt-or-decrypt-the-key-file)

## Vocaboulary
 - `Data file` a file containing data in CSV (Comma Separated Values) format, possibly exported from Excel.
 - `Key file` a file containing a "dictionary" for mapping values (such as person and company names) to sequence numbers.
 - `Encryption key` a "password" used to encrypt/decrypt the key file. If this key is lost, it is not recoverable.
 - `Clean` the process of normalizing values according to a set of rules. For example removing trailing white space or ensuring a name is UPPER CASE.
 - `Anonymize` the process of replacing recognizable identifiers (such as person or company names) with unrecognizable sequence numbers. This is done in order to make it harder to identify individuals or companies in a set of data (for people without access to the key file).

## Data cleaning information
This section describes how the various data cleaning settings change the data and what they check for.

### General
 - Removes white space from the start and end of the field. `~~~~Some data~~~~` -> `Some data` (`~` represents space: ` `)

### Name
 - Removes white space from the start and end of the field. `~~~~Some data~~~~` -> `Some data` (`~` represents space: ` `)
 - Simplifies names `Last Name, First Name` -> `First Name Last Name`
 - Removes trailing commas. `Alex Minsy Smith,` -> `Alex Minsy Smith`
 - Checks for shortened names. `Alex M. Smith` -> Shortened names are not allowed
 - Checks for names with multiple commas. `Alex, Minsy, Smith` -> Multiple commas are not allowed
 - Checks for names with parentheses. `Alex Minsy Smith (CEO)` -> Names with parentheses are not allowed

### Company
 - Removes white space from the start and end of the field. `~~~~Some data~~~~` -> `Some data` (`~` represents space: ` `)
 - Makes company names UPPER CASE, in accordance with [Brønnøysundregistrene](https://brreg.no). `Company Name` -> `COMPANY NAME`
 - Normalizes company type identifier and moves it to the end of the field, in accordance with [Brønnøysundregistrene](https://brreg.no).
   - `A/S COMPANY` -> `COMPANY AS`
   - `COMPANY A.s.` -> `COMPANY AS`
   - `asa COMPANY` -> `COMPANY ASA`