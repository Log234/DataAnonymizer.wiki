This is a comprehensive guide on how to process data with the DataAnonymizer.

1. Open the Excel sheet you wish to process
2. Click File -> Save As and select `CSV (Comma delimited) (*.csv)`
(Note: This will only save the currently open sheet. If the file has more sheets/pages, they need to be saved individually.)
![image](https://user-images.githubusercontent.com/2419963/157924622-8b7532fb-eb10-4c9a-9a34-adbfdab2bc48.png)
3. Open DataAnonymizer
4. Click `Select data file` and select the CSV file you saved previously.
5. If you have an existing key file, click `Select key file` and select it.
6. Click next.
![image](https://user-images.githubusercontent.com/2419963/157925485-737d8f2f-443d-4f57-b606-b43e10e9dc03.png)
7. If the key file is encrypted, you will see a page for entering the encryption key. Enter the key and click next.
![image](https://user-images.githubusercontent.com/2419963/157926295-199beaf9-aa97-4df6-8484-f33234abf8bd.png)
8. Next, you will see a window where you can choose how each data column should be cleaned and if it should be anonymized. Select the options you want and click next.
 - `Column name` shows the title of the column (the value of the first row) from the Excel sheet.
 - `Data example` shows an example of what the data in that column looks like.
 - `Anonymize field` provides you with a check box per column. If it is checked, the program will replace the values in the column with sequence numbers.
 - The remaining column contains various data cleaning methods. Select the method that matches the content of the column (Name for person names, Company for company names and General for everything else).
![image](https://user-images.githubusercontent.com/2419963/157931511-b17d0428-e913-431c-be3b-0ce00309087c.png)
9. Click `Save data file` and select where to save the cleaned and anonymized data.
10. Click `Save key file` and select where to save the key file.
11. **If the key file should be encrypted**, ensure `encrypt` is toggled on.
12. Click `Next`.
![image](https://user-images.githubusercontent.com/2419963/157932784-ea2ce394-cf80-4703-b1d1-a37b382fa958.png)
13. If `encrypt` was selected, but the key file was not previously encrypted, the program will generate an encryption key for you.
14. Store the encryption key in a secure location (**It cannot be retrieved after the fact**).
15. Close the program.
![image](https://user-images.githubusercontent.com/2419963/157933453-d599e968-62e5-4b81-beda-43b80cc6e3f4.png)
