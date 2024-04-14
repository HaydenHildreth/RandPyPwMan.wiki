# Installing SQLite3 on Windows

##  Downloading SQLite binary 
Go to [sqlite.org/download.html](https://www.sqlite.org/download.html), choose sqlite-tools-win32-x86-*******.zip to download.

##  Copy binary to installation folder 
Create a folder inside C:\Program Files named sqlite. Extract the downloaded zip and put all three binary files in this folder.

##  Add path for sqlite binary
Hit Windows key and find for edit the system environment variables control panel shortcut and open it.

Go to environment variables, chose Path variable and add C:\Program Files\sqlite to the path.

## Verify Installation
Open new command prompt (cmd) and execute this to check sqlite3 version and confirm the installation:
```
sqlite3 --version
```