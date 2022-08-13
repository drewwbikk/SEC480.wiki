## Walkthrough: From Installer ISO to Ingested Files

Instructions to download ISOs from OS Vendors are located [here](ISOs).

Instructions for Windows is located [here](Walkthroughs#windows).

Instructions for Unix/Linux is located [here](Walkthroughs#unix).

## How to Use The Scripts

There are two ways to use this program, either through the interactive menu, or by running the python scripts individually. This wiki will describe how to utilize the scripts individually, as the script with the interactive menu contains instructions as it's being used.

A detailed explanation of each script can be found [here](code-walkthrough).

### binary_location.py

The interactive menu takes no parameters when called, and can be called through the binary_location script as shown below:

```
py .\binary_location
```

It takes no parameters since information is input interactively.

### new_db.py

This script should be run the first time this program is used. It creates the database (if there isn't one in the directory), and creates the file_paths table that is used to store the data. It takes no parameters, and therefore can be called as shown below:

```
py .\new_db.py
```

The script will confirm through output to the console that the database was created, or it will output any error creating the database. 

### ingest_files.py

This script should be run after following steps outlined [here]() to get a CSV of file paths from a Windows OS. This script takes three parameters: the name of the OS (including versioning), the path to the CSV file, and the type of OS (windows or unix). 

How to call the script:

```
py .\ingest_files.py <os_name/version> <path_of_CSV_file> <os_type: windows|unix>
```

Example:

```
py .\ingest_files.py "windows10" "file_list.csv" "windows"
```

Follow the walkthroughs for [Windows](Walkthroughs#windows) and [Linux](Walkthroughs#unix) to obtain CSV files to use with this script.

### new_iso.py

This script should be run if you want to enumerate file paths in a disk image (ISO) file. While this script technically works with Unix-based OS types, this is not the primary purpose, since this script does not specifically filter for executables for this OS type. The process outlined [here](Walkthroughs#unix) is the preferred process for Unix-based OS types.

This script takes three parameters: the file path of the image file, the name of the OS (including versioning), and the type of OS (windows or unix). 

How to call the script:

```
py .\new_iso.py <path_of_ISO_file> <os_name/version> <os_type: windows|unix>
```

Example:

```
py .\new_iso.py "isos\Windows10.iso" "windows10" "windows"
```

Note: The PowerShell script included in this package (new_iso.ps1) should not be called directly. It is used by the python script to mount the disk image file.

### search.py

This script should be run to search against the database. It takes in two inputs: the file name to search for, and the OS name to filter by. The script searches for values containing the parameters rather than exact matches to the parameters. This behavior can be changed by modifying the script, outlined [here](Code-Walkthrough#searchpy).

How to call the script:

```
py .\search.py <file_name> <os_name/version>
```

Example:

```
py .\search.py cmd.exe windows10
```


### test_files.bash

This script should only be run inside a live Unix/Linux-based OS to generate a list of executables and their file paths. The script takes no parameters and can be called as shown below:

```
bash ./test_files.bash
```

Related instructions on how to prepare an OS for this script can be found [here](Walkthroughs#unix).