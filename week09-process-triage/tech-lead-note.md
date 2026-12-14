Tech Lead note.

The alert of high CPU usage on web09 was caused by a hun nginx process with PID 5502 consuming 
97.8% of CPU usage. Initial attempts of termination had failed and was returning messages of
"operation not permitted" return messages. The account had been lacking root priveledges and
couldn't send signals to processes owned by www-data. After terminating the ruNaway process and
replacing it, it returned to serving http traffic at a healthy rate. With service being restored,
it is still unknown what root trigger caused it. If such events persist it wouldn't be a bad idea 
to elevate it.
