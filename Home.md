Welcome to the DataAnonymizer wiki!

## Guides
Here is an index of the various guides available:
1. [How to process data with DataAnonymizer](https://github.com/Log234/DataAnonymizer/wiki/How-to-process-data)
2. [How to install/update the program](https://github.com/Log234/DataAnonymizer/wiki/How-to-install-update-the-program)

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
 - Makes company names UPPERCASE in accordance with [Brønnøysundregistrene](https://brreg.no). `Company Name` -> `COMPANY NAME`
 - Normalizes company type identifier and moves it to the end of the field, in accordance with [Brønnøysundregistrene](https://brreg.no).
   - `A/S COMPANY` -> `COMPANY AS`
   - `COMPANY A.s.` -> `COMPANY AS`
   - `asa COMPANY` -> `COMPANY ASA`