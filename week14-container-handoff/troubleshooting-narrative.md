1.) What went wrong or could have gone wrong

Initially had issues with connectivity issues and was getting
"connection refused" returns.

2.) What evidence you checked first:

proper port availablility which 8080 was.

3.) What you tried

proper port availablility which I suspected I may have misconfigured.
8080 was available though.

4.) What fixed it or what you would try next

refreshed the session and it started working properly.

5.) How you verified the result

Curl -I verification

6.) What the security or reliability impact was

By keeping tasks run as "root" priviledge escalation risks.
consistently verifying reachability also keeps outages to a minimum.
