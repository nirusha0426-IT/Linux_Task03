Linux Task 03 – Process Management, System Monitoring & Shell Scripting

* Objective : To learn Linux process management, system monitoring, service monitoring, and basic shell scripting.

* Tasks Performed

1.  Process Monitoring using commands 
- ps
- ps aux
- top
- htop (if available)

2. Learned about:
- Processes
- PID (Process ID)
- CPU and Memory usage

3. Process Management

- Created a process using sleep 300

- Found its PID using ps aux | grep sleep

- Terminated the process using kill PID / kill -9 PID

4. System Monitoring using commands :

I) free -h
II) df -h
III) uptime
IV) uname -a

5. Collected:

RAM information
Disk usage
System uptime
Kernel version
Service Monitoring

6. Checked system services using:

systemctl status ssh
systemctl status NetworkManager

7. Shell Scripting

Created a script named system_report.sh

The script displays:
Current User
Hostname
Date & Time
Current Directory
Memory Usage
Disk Usage
Security Monitoring Commands

8. Researched:

netstat
ss
who
w
last


* Conclusion :

This task provided hands-on experience with Linux process monitoring, process management, system resource monitoring, service management, and basic shell scripting.


