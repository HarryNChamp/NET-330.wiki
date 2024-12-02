# Beginning Notes

For other notes of subnetting and binary notes, see [assignment 1-1](https://github.com/HarryNChamp/NET-330/wiki/Assignment-1%E2%80%901-(And-subnetting-notes))

![image](https://github.com/user-attachments/assets/bade8301-8e0c-402e-a3ae-9d2ba6216aa5)

Subnet table:

![image](https://github.com/user-attachments/assets/cf57dc85-9e4a-458c-864d-cf9322967089)

[Cidr Cheat Sheet](https://pbxbook.com/other/cidrcheat.html)

# DHCP (Dynamic Host Configuration Protocol)

* How does a computer receive and IP Address?
    * Statically: Manually entered by the admin
    * Dynamically: Automatically assigned by the network 

* DHCP is used to automatically assign IP Addresses

* Information needed for DHCP:
    * IP Address
    * Subnet
    * Default Gateway/Router
    * DNS Server Address

DHCP is essentially like walking around a city and asking everyone for directions on where to go.

* Client has no idea what network it's on, so it sends out a broadcast asking for help.
    * If DHCP hears this broadcast it will respond with an IP address that the client can use.

How does a group of system reach DHCP if they're on a different subnet?
* You can get the router to forward it to the IP address of the DHCP server.

* Key Fields of a DHCP Header: 
    *Operation Code: Indicates if this is a request or a reply
    
    *Hardware Type: Type of HW address
    
    *Hardware Length: Length of HW address
    
    *Transaction ID: Random number used to pair requests and replies (since UDP is connectionless)
    
    *Client IP Address: Eventual client IP
    
    *Your IP Address: Offered client IP
   
    *Server IP Address: IP of DHCP server
   
    *Gateway IP Address: Default gateway IP
    
    *Client Hardware Address: Client's MAC

DORA

* Discover: Client attempts to discover a DHCP server
    
* Offer: IP lease offer from server to client
    
* Request: Client requests to use the IP lease sent by the server
    
* Acknowledge: Server sends acknowledgement to client that the lease was accepted. 

**DHCP Renewal:** Process for client to request continued use(renewal) of its lease.

**DHCP Rebinding: If the server does not respond to the client's renewal requests, we eventually reach the rebinding phase.**

**DHCP Expiration: If no server responds before the lease ends, the lease expires and the IP is released.**

When making an environment, what do we need to plan for?
* Physical equipment:
    * Switches
    * Routers
    * Servers for central services (DHCP, DNS)
    * Cabling
    * Wireless
* Equipment placement and connectivity
* Ip Addressing and subnet design
* Network security and segmentation

Hierarchical Internetworking Model: 
Multi-tier architecture divides enterprise networks into three or four layers:
* Border
    * Connect to Internet (Routing/Layer 3)
* Core
    * Dumb and Fast (Switching/Layer 2)
* Distribution:
    * Smart! (Routing/Layer 3)
* Access (or Edge) Layer
    * Wireless AP's and Switches
    * Access VLANs (Layer 2)

To make sure that we don't have to remember the IP address of every website we visit, we use DNS. 

DNS Hierarchy:
    * Root server
        * Top-Level-Domain Servers (TLD) 
            * Authoritative Servers

* Root Server
   Authoritative name servers that serve the DNS root zone

* TLD Servers
    * Responsible for domains like .com, .net, .org, .gov

Using nslookup to view servers at each level

C:/> nslookup set type=ns
using '.' will return the root server names/IPs
using 'edu.' will return the .edu TDP server names/IPs
using 'champlain.edu.' will return the champlain.edu DNS server IP

DNS has two methods of resolution, iterative and recursive.

When a client sends an iterative request to a name server, the server responds with the name of another server that has that info

With recursive resolution, a client sends a request to a server and that server sends requests to other servers to find the necessary records. It then returns them to the client.

* Not all servers support recursion. 


## Why do we segment networks?
* Reduce size of broadcast domains
* Restrict unnecessary traffic crossing long distance and/or slow links
* General Security

One of the primary rules of InfoSEC is least privilege
* Providing network access to servers/services introduces risk, therefore, limit access to only those remote systems that need it.

If a system is not connected to any network or is on a private network, you would use network connections and routing devices to control access to a system. 

* Network Defense Techniques
   * Network Address Translation (NAT)
   * Access Control Lists (ACL)
   * Firewalls

* Planning/Layout Solutions
   * Network Zoning

**Network-based Defenses: Access Control**

* Routers- devices that "route" traffic between different networks
   * Can create routing rule to control which networks can communicate
   * Can create Access Control Lists (ACLs) to drop certain types of traffic
      * Spoofed addresses
      * Certain protocols

** Load-Balancing Concepts **
* Distribution of workload across multiple computing resources

*Can load-balance many resources including
    * network links
    * computers/servers
    * CPUs
    * disk drives

**Why would you load balance?**
* Efficiency
    * Optimize resource use
* Performance
    * Maximize throughput
    * Improve performance
* Availability  
    * Minimize overload of single resource
    * Increase availability through redundancy
* Elasticity
    * Grow services based on demand
* Security 
    * Resource isolation and protection 
    * Supports "zoning" efforts

Network vs. Server/Service Load Balancing

* Network Load-Balancing
    * Balance traffic across network links
    * Handled with routing and other protocols
    * Provides redundancy
    * Provides link selection based on criteria

* Server/Service Load Balancing (SLB)
    * Providing a single service using multiple servers on the back-end
    * Highly customizable and widely-used in modern enterprises
    * Performance, security, elasticity, redundancy all popular reasons

** Layer 3 - SLB **
* Layer 3 SLB only uses the IP addresses of different servers
* DNS RoundRobin is an example of Layer 3 SLB

** Layer 4 - SLB **
* Layer 4 SLB only uses the IP addresses of different servers
* Layer 4 SLB usually uses dedicated load-balancer systems
* Load Balancers host "Virtual IPS" with the IP and port that end users use to access a server
* The Load-balancer than brokers the connection with a server in the "backend" or "pool"

** Layer 7 - SLB **
*Layer 7 Load-Balancer do Full-Packet Inspection

*Why?
    * Make decisions based on URLs and/or
    * Headers
    * Content and other tags/metadata

** SLB and Security **
* Zoning 
    * Load-Balancers allow backend servers to be protected behind firewalls on private VLANs
    * End users don't connect directly to server - but have to pass through the load balancer
    * Reduces exposed attack surface on the backend servers
* DoS and other protections
    * Advances Load-Balancers can offer protections against resource exhaustion of servers and other DoS techniques
    * Layer 7 inspection allows for integration with application firewalls

**SSL/TLS Offload** 
    * Many Load-Balancers provide SSL/TLS "offload"
    * Allows servers to focus on their primary services
    * Why?
        * SSL/TLS can be processor intensive
        * Allows servers to focus on their primary services
        * LB's can have optimized hardware modules to handle encryption quickly
        * Minimal risk if the links between LB and servers are physically secured


