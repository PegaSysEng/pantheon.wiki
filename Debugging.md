

# FAQ
* How do I tell if my firewall is correctly configured to accept incoming connections? 
** pantheon.log lists incoming connections.  If you see "Successfully accepted connection from" in the log, connections are getting through the firewalls. Example:

    2018-10-16 12:37:35.479-04:00 | nioEventLoopGroup-3-1 | INFO  | NettyP2PNetwork | Successfully accepted connection from 0xa979fb575495b8d6db44f750317d0f4622bf4c2aa3365d6af7c284339968eef29b69ad0dce72a4d8db5ebb4968de0e3bec910127f134779fbcb0cb6d3331163c
