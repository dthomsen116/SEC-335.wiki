David Thomsen

1-23

Active Recon/Scanning



* Scanning Goals
    * Find live hosts	
        * ICMP and/or TCP/UDP network scans
    * Finding open ports on live hosts
        * TCP/UDP port scans
    * Gather info on firewall and IDS/IPS
        * Examine results and outputs
* ICMP -internet control messaging protocol
    * Layer 4 - carried over IP at layer 3
    * Ping is most directly used icmp command
* Ping sweep
    * Scanning Method using ICMP to look for live hosts across entire networks
    * Pros
        * Simple and effective first pass 
    * Cons
        * Noisy and can be obvious
        * Many network security devices use ICMP
        * Not all systems respond to echo requests
* TCP/UDP Scanning
* **NMAP MOST WIDELY USED TOOL**
    * Pros
        * Can be more reliable and less noisy if you target specific ports
    * Cons
        * Can be slow especially with many ports
* NMAP can determine
    * The computers that are active on the target network,
    * Listening ports
    * What service is running on those ports 
    * OS
    * User credentials
* NMAP default scan
    * Discovery
        * ICMP echo
        * TCP SYN to port 443
        * TCP ACK packet to port 80
        * And an ICMP timestamp request
        * Then performs an 1000 port scan
        * Has an option to do host discovery without a fill port scan
    * -sS Syn Scan
        * Default scan option used when no scan option is defined
        * Can be intentionally initiated when the -sS option is set
        * This scan initiates a TCP connection with the target but never completes the three-way handshake
        * AKA SYN Scan: It sends a SYN but does not send the final ACK
    * -T3 Normal timing
    * Standard output to monitor
    * Simple port mapping to a list of services
        * Nmap-services
    * –sT TCP Connect Scan
        * Scan can be used to gather more info about the target as a full TCP connection is made w the targeted host
    * –sU UDP Scan (Must be root)
        * Unlike scanning TCP ports, UDP scans expect to receive replies back from systems that have the tested ports closed
        * If the packet sent elicits a response from the target, then the port being probed is open
        * If no response is received, then the port could be open or could be filtered by a device like a firewall
    * NMAP port options
        * -p [port ranges] (only specific ports)
            * Port #
            * Ranges (1-1016)
            * -p- is a shortcut to scan 1 through 65535
            * Commas separate ports and ranges
        * When scanning:
            * T = TCP
            * U = UDP
            * S = SCTP
            * P - IP Protocol
                * Example, the argument -p U:53,111,137,T:21-25,80,139,8080 would scan UDP ports 53, 111,and 137, as well as the listed TCP ports.
* ARP Ping - Host Discovery
    * On a local subnet - nmap will do arp pings
    * ARP converts IP addresses to MAC addresses w layer 2 broadcasts
* NMAP Service and Version Detection
    * Seeing an open port is useful but understanding the service on the port is more important
    * NMAP service version sends version specific probes to open ports 
    * Can reveal info such as a particular or application and version of service
        * Do host discovery and port scanning first
        * Then perform -sV (performs service detection) against specific ports (using -p [ports])
* NMAP OS Fingerprinting
    * -o (not zero) calls the OS fingerprint test
    * --osscan-limit (Limit OS detection to promising targets)
        * OS detection is far more effective if at least one open and one closed TCP port are found. Set this option and Nmap will skip OS detection against hosts that do not meet this criteria. This can save substantial time
    *  --max-os-tries (Set the maximum number of OS detection tries against a target)
        * If cannot fingerprint on first try nmap will try 4 more times by default
        * This can be slow, so may want to set to lower value