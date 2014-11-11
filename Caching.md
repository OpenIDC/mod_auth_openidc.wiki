###Caching

**mod_auth_openidc** implements server-side caching across different Apache processes through
one of the following options:

1. *shared memory* (default)  
   shared across a single logical Apache server running
   as multiple Apache processes (using mpm_prefork) on the same machine
2. *file storage*  
   in a temp directory - possibly a shared file system across
   multiple Apache processes and/or servers
3. *memcache*  
   shared across multiple Apache processes and/or servers, possibly
   across different memcache servers living on different machines
4. *Redis*  
   shared across multiple Apache processes and/or servers, possibly
   across different Redis servers living on different machines, with
   an option for persistency across reboots and upgrades
