
1.) One process because stuck in a runaway state taking up 97.8% of CPU usage.

2.) First inspected the active processes and filtered by CPU utilization leading us to PID 5502

3.) Initially tried to stop the process directly, but lacked proper priviledge. 

4.) sudo kill 5502 successfully terminated the process.

5.) it was verified by nginx creating a replacement that was running at a normal amount of CPU 
usage

6.) The permision boundary of Kernel did it's job of preventing a unpriviledged user from causing
changes to these processes.
