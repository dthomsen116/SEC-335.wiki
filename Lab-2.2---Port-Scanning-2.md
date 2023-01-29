# Thomsen Tech Journal

## Stated Goal of the Assignment

Expand on the Lab 2.1


## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**

Listed below. Steps described include the commands used as well as the descriptions. 

- `nmap`

> refer to : [Lab 2.1](https://github.com/dthomsen116/SEC-335/wiki/Lab-2.1---Port-Scanning-1#useful-commands)



## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1. Config a new Windows box to have the same ip range as the kali box

2. To compare the traffic that both boxes make on the network, a series of tests is done. 

> - Ping Windows from Kali (Fails) 

> - Ping Kali from Windows (Succeeds)

> - Wireshark capture with a filter of the windows machine's ip

> - nmap against tcp/9999

> - Find the ARP request in the wireshark capture

3. Enable Remote Desktop Services on the Windows machine then do an nmap scan for the rdp/tcp port. 

4. Using additional NMAP commands, alter the nmap scan. (All tags have been listed here: [Lab 2.1](https://github.com/dthomsen116/SEC-335/wiki/Lab-2.1---Port-Scanning-1#useful-commands))

> - Add the -sV flag to your previous nmap scan

> - Replace -sV with -A to attempt to derive more information on the host and exposed service.

> - Run an nmap scan against your windows 10 system.  Only target tcp ports 1-6000.


5. Open more ports on the windows machine by turning on network discovery as well as file and printer sharing. 

6. Rescan using additional tags and alter the scan a few times.

> - Rescan ports 1-6000

> Should see three more ports

> - Run a version scan against only the ports exposed above

> - Increase the output by running OS Detection, Version Detection, Script Scanning and traceroute against the exposed ports from your previous scan



## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

N/A


## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
