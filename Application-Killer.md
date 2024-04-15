# Application Killer

## Functions

`main(String[] args)`

This function initializes the list of banned processes (bannedProcesses) with the names of processes to be terminated. Creates a Timer object and schedules a TimerTask to run the checkAndTerminateProcesses() method periodically.

`checkAndTerminateProcesses()`

This method is responsible for checking running processes and terminating the banned ones. It executes the tasklist command using ProcessBuilder to get a list of all running processes. Reads the output of tasklist command line by line and checks if any of the process names contain a banned process name. If a match is found, it extracts the Process ID (PID) using the getPID() method and terminates the process using the terminateProcess() method.

`getPID(String tasklistOutput)`

This method extracts the Process ID (PID) from the output of the tasklist command. It takes a line of tasklist output as input. Splits the line into parts using whitespace as a delimiter and returns the second part which represents the PID.

`terminateProcess(int pid)`

This method is responsible for terminating a process given its Process ID (PID). It executes the taskkill command using ProcessBuilder with appropriate parameters (/F for forceful termination and /PID to specify the PID). Waits for the process to complete using process.waitFor(). Prints a message indicating that a process has been terminated.

## How It Works
The program starts by populating the bannedProcesses list with the names of processes that are to be terminated. It then creates a timer that executes a task every few seconds (specified interval) to check for running processes. Inside the task, it executes the tasklist command to get a list of all running processes. For each line in the output of tasklist, it checks if the process name matches any of the banned processes. If a match is found, it extracts the PID of the process and terminates it using the taskkill command. The termination process is done forcefully (/F flag) to ensure the process is terminated even if it is not responding. Upon successful termination, a message is printed indicating that a process has been terminated.

## Usage
1. Compile the Java code using `javac AppKiller.java`.
2. Run the compiled program using `java AppKiller`.
3. The program will start monitoring and terminating the specified processes.


## App Selection
The Desktop Application has the App Killer incorporated into it, allowing the user to simply select which apps they want to block during the creation of a session. The user will click on the checkbox of the apps they want to block and the application will send a list to the App Killer. A safeguard has been built in where if the user selects no apps, then all apps will be added to the list as a way to mitigate any means of tricking or rigging the system. 

By default the list of blocked applications are:

`['Firefox.exe', 'MsEdge.exe','Opera.exe']`

These are all blocked from the start as a way to make the user use Google Chrome and the web extension with our application.