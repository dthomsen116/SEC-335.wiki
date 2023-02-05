# Thomsen Tech Journal

## Stated Goal of the Assignment

DNS can be a treasure trove of information for penetration testers.  Hostnames, naming conventions, hierarchical namespaces and of course IP resolution can focus your attack efforts.  A misconfigured DNS server can also provide a great deal of information.



## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**



## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1. Rewrite the portscanner to make portscanner2 where it scan against a network and a port, revealing which machines on the network have the port open. 

![image](https://user-images.githubusercontent.com/71229951/215616375-c0d1bd25-62f5-4b16-b332-a078fb36cbfd.png)

2. Connect your Kali box to git and push the files that are being worked on

3. Write a new script (dns-resolver.sh) that takes a network prefix and a specific dns server in which to perform a lookup

4. Using Nmap Find DNS Servers but:

> skip host discovery

> use a grepable output to send results to dns-servers2.txt

> only scan for a single tcp port across 10.0.5.0/24

> only report "open" ports

> see if you can use a bash 1 or 2 liner to list the unique IP addresses that respond to DNS loo4. Using Nmap Find DNS Servers but:

> ![image](https://user-images.githubusercontent.com/71229951/216847972-103da9bd-57d4-48c1-85ce-47dc566cb435.png)

5. Use Grep/Cut/Etc to format the output


## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

1. In Deliverable 6 (pictured below), I was not able to figure out why my scan was not working. After many attempts of changing tags, commands, etc., I had realized I typed in the wrong dns address.

- ![image](https://user-images.githubusercontent.com/71229951/216480297-54c85ddc-fd69-4694-94f6-32419265358e.png)

2. For deliverable 7, I am having issues with correcting the command to only include the IPS. Picture and progress below.

- ![image](https://user-images.githubusercontent.com/71229951/216486055-00f7e9e8-0ad3-4ce4-8dee-88318902b549.png)


## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

- ![image](https://user-images.githubusercontent.com/71229951/216840775-69d6ee8b-997a-47b0-bddb-33ee43889c29.png)

> I had the `grep -E` field incorrect and I have it rewritten here.  

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
