This is the page for the documentation for the Application Killer.

Class Structure:
 AppKiller: Main class responsible for managing the process termination functionality.2. 
  bannedProcesses: A list containing the names of processes to be terminated.
  main: Entry point of the program. It initializes the list of banned processes and schedules a timer task to periodically check and terminate them.
  checkAndTerminateProcesses: Method to check for running processes and terminate the banned ones.
  getPID: Method to extract the Process ID (PID) from the output of the tasklist command.
  terminateProcess: Method to forcefully terminate a process using its PID.

How It Works:
The program starts by populating the bannedProcesses list with the names of processes that are to be terminated. It then creates a timer that executes a task every few seconds (specified interval) to check for running processes. Inside the task, it executes the tasklist command to get a list of all running processes. For each line in the output of tasklist, it checks if the process name matches any of the banned processes. If a match is found, it extracts the PID of the process and terminates it using the taskkill command. The termination process is done forcefully (/F flag) to ensure the process is terminated even if it is not responding. Upon successful termination, a message is printed indicating that a process has been terminated.

Usage:
1. Compile the Java code using javac AppKiller.java.
2. Run the compiled program using java AppKiller.
3. The program will start monitoring and terminating the specified processes.


Customization:
You can customize the list of banned processes by adding or removing entries in the bannedProcesses list.
Adjust the interval of process checking by modifying the delay value in the timer.schedule method call.