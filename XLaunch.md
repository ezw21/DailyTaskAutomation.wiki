# Intro
The Windows Subsystem for Linux lets developers run a GNU/Linux environment — including most command-line tools, utilities, and applications — directly on Windows, unmodified, without the overhead of a traditional virtual machine or the dual-boot setup.


## Setup

_**Download and install VcXsrv.**_
[X-Server in Windows](https://sourceforge.net/projects/vcxsrv/)

1. WindowTaskScheduler > Create Task
2. Download launchX.ps1 script | Clone the repo
3. Modify the XLauncherPath & logPath (Open with Notepad)
3. Follow the setup below on each specific tab

### General 
![General](https://user-images.githubusercontent.com/62361535/149839605-ed8cf761-46d3-4d7a-8716-a22364a5ee2f.PNG)
### Trigger
![Trigger](https://user-images.githubusercontent.com/62361535/149839695-d9e64f95-1cb0-4b4c-93f5-9adc352827b9.PNG)
### Action
![action](https://user-images.githubusercontent.com/62361535/149839699-074b90c3-35ea-4e08-ab38-2175e829abde.PNG)

Program/Script : `powershell.exe -file "C:\Users\YOUR_PATH\launchX.ps1"`
### Condition
![conditions](https://user-images.githubusercontent.com/62361535/149839702-5442485f-dc10-418e-9d98-22cd4444a972.PNG)
### Setting
![setting](https://user-images.githubusercontent.com/62361535/149839704-59394b54-e171-4070-9506-bea5fd2b224c.PNG)
## Logging and Test
1. Logging is provided for troubleshooting, modify logPath in the script to desire directory | empty str to disable 
![XLauncherLog](https://user-images.githubusercontent.com/62361535/149840654-2ea74828-1dd1-47e6-aaf6-8d750513ae4d.PNG)
2. Open Task Manager, Details Tab, vcxsrv.exe should be running