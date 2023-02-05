# Thomsen Tech Journal

## Stated Goal of the Assignment

Use Wireshark to see DNS using both TCP and UDP




## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**
 
- `nslookup`

- `nmap`


## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1. nmap scan 10.0.5.22 in a way that uses both TCP and UDP

> nmap 10.0.5.22 -p 53 -sT -sU -sV

2. Run nslookup against 10.0.5.21 using the dns server 10.0.5.22 and view the wireshark capture

3. Figure out how to coax nslookup to use tcp and repeat the lookup, continuing to capture packets to tcp/udp 53.

> nmap -vc 10.0.5.21 10.0.5.22 

4. Wireshark capture a zone transfer 

> ![image](https://user-images.githubusercontent.com/71229951/216847603-1603bf48-e0e1-4d1a-95ae-cbf6460153e4.png)


## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

N/A

## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
