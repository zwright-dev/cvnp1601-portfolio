1.) State

The ps aux --sort=-%cpu | head -3 command executed successfully, identifying a runaway 
nginx: worker process (PID 5502) consuming 97.8% of the CPU under the user www-data.
Both kill 5502 (SIGTERM) and kill -9 5502 (SIGKILL) failed immediately, returning bash: 
kill: (5502) - Operation not permitted.

2.) Root Cause

In Linux, an unprivileged user can only send kill signals to processes owned by their own user 
account. Because PID 5502 is owned by www-data and the trainee ran kill without elevated sudo 
privileges the kernel rejected both signal attempts.

3.) Remediation

Elevate privileges using sudo to send a sugterm termination signal to the process first, 
rather than immediately jumping to -9.

4.) Verification

1.) Process & CPU utilization check: Re-run "ps aux --sort=-%cpu | head -5" (or ps -p 5502) to 
verify that PID 5502 is no longer running and that overall CPU usage has returned to normal levels.

2.) Service health check: Verify that Nginx is still actively serving requests by running
systemctl status nginx or testing an endpoint locally with curl -I http://localhost.

