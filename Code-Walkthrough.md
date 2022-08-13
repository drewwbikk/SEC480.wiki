## binary_location.py

[Link to script](https://github.com/drewwbikk/SEC480/blob/main/binary_search.py)

This script is a centralized way to access the related scripts of the program. Through a CLI menu, an option is taken in via user input, and functions from the related scripts are called to perform actions like ingesting files, searching the database, and enumerating a new disk image.

## ingest_files.py

[Link to script](https://github.com/drewwbikk/SEC480/blob/main/ingest_files.py)

This script is what takes a list of filepaths in CSV format (process outlined [here](Walkthroughs), and inputs it into the SQL database. 

This script starts by establishing a connection to the database and opening the CSV file. Then, the script parses the CSV file differently, depending on if the filesystem is a Windows-type, or a Unix/Linux-type. Regardless, it parses the CSV into a `data` variable by comma-separated columns. 

If the OS type is Windows, a CSV entry (row) would look similar to the following:

```
"8a2122e8162dbef04694b9c3e0b6cdee","f1efb0fddc156e4c61c5f78a54700e4e7984d55d","Windows 10.vmdk\Partition 2 [50637MB]\NONAME [NTFS]\[root]\Windows\System32\cmd.exe"
```

Since the CSV items are already separated by columns, the script parses through the last item, `"Windows 10.vmdk\Partition 2 [50637MB]\NONAME [NTFS]\[root]\Windows\System32\cmd.exe"` in this example.

The script evaluates whether the program ends with `.exe` or `.dll`, and if it's not in the `WinSxS` or a hidden directory. These are the criteria for being an executable file for the purposes of this program.

If those conditions are met, the file path is gotten by splitting the string by `[NTFS]`, leaving only `\[root]\Windows\System32\cmd.exe`. `\[root]\` is then replaced with `C:\` to mimic the default root drive naming convention of a Windows-type OS. 

The file name is then grabbed as the string after the last `\`, and this information is all put into an array, that will be inserted into the database later.

If the OS type is something other than Windows, like Linux or Unix, a CSV entry (row) would look similar to the following:

```
"ELF","/usr/bin/bash"
```

Since the CSV items are already separated by columns, the script parses through the last item, `"/usr/bin/bash"` in this example.

The script does not need to evaluate whether the file is an executable, since this was done live in the OS, using the [test_files.bash](code-walkthrough#test_filesbash) script.

The script only needs to remove the double quotes to get the file path.

The file name is then grabbed as the string after the last `/`, and this information is all put into an array, that will be inserted into the database later.

The SQL statement, `INSERT INTO file_paths (file_name, os_name, file_path) VALUES(?, ?, ?)` is used to insert all items of the array into the database, including the file name, OS name, and the full file path. 

## new_iso.py

[Link to script](https://github.com/drewwbikk/SEC480/blob/main/new_iso.py)

This script is essentially a wrapper script that calls a PowerShell script, `new_iso.ps1`. This script then takes the output TXT file from PowerShell and inserts the data into the database using the same process as `ingest_files.py`.

## new_iso.ps1

[Link to script](https://github.com/drewwbikk/SEC480/blob/main/new_iso.ps1)

This script mounts an ISO file, enumerates the file system, and returns a TXT file with a list of file paths.

The script first mounts the ISO to a disk on the host machine. It then gets a list of file paths, filtered depending on if the OS type is Windows or Unix/Linux. 

If the OS type is Windows, the script filters by `.exe` or `.dll`, throughout all files Windows can see.  Then, it adds the results to a list.

For Unix/Linux-type OS, the script does not filter the files. The bash script should be used to get a definitive list of executables for that OS type. However, it is still technically possible to use this PowerShell script with that OS type. It will format file paths with `/` instead of `\`, and add the results to a list. The script will then write that result list to a TXT file for the Python script wrapper to ingest.

## search.py

[Link to script](https://github.com/drewwbikk/SEC480/blob/main/search.py)

This script searches the database for a file name and OS name, and returns the resulting path.

First, a connection to the database is established. Then, the following SQL statement is prepared: `SELECT * FROM file_paths WHERE file_name LIKE ? AND os_name LIKE ?;`. This SQL statement returns all rows from the file_paths table where the file_name is like a passed value, and the OS name is like a passed value. 

Those values are passed through from the parameters of the function/script. The values then get `%` added to each side, to allow for searches in the database containing the values, and not just explicitly matching the values. This addition could be removed from the script to search for exact matches only.

The SQL statement is then executed, and for each result, the OS name and file path are printed to the user. 

## new_db.py

[Link to script](https://github.com/drewwbikk/SEC480/blob/main/new_db.py)

This script creates a new database and table, and should be run the first time this program is being used. 

The script starts by trying to open a connection to a database at a named path. This will create the database file if it doesn't exist, or open an existing database file if it already exists. If successful, the script will then create the table.

Using the following SQL statement, the script creates the table:

```
CREATE TABLE IF NOT EXISTS file_paths(
    "file_name" TEXT NOT NULL,
    "os_name" TEXT NOT NULL,
    "file_path" TEXT NOT NULL);
```

Broken down, this states to create the table `file_paths` if it doesn't already exist with three columns: `file_name`, `os_name`. amd `file_path`.

## test_files.bash

[Link to script](https://github.com/drewwbikk/SEC480/blob/main/test_files.bash)

This script is to be run on a live Unix/Linux-type OS to generate a list of executables and their file paths. Instructions to run this script can be found [here](Walkthroughs#unix).

The script starts by defining the output CSV path, and the Mime-Type to look for when enumerating the file paths. 

The script then iterates through every file of type file (this excludes directories) in the `/` base directory, and evaluates whether the Mime-Type is ELF. If it is, the file type and file path is added to the output file. 
