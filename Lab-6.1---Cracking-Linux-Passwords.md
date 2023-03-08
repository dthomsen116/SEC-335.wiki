# Thomsen Tech Journal

## Stated Goal of the Assignment

💡Ok, we've exhausted our password guessing tricks and now we need to see what we can do to derive passwords from hashes that we have recovered from an exploited system.  There are several tools we can use.  This lab will continue our adventures against bios.shire.local 

### [Submission](https://github.com/dthomsen116/SEC-335/blob/main/SubDocs/Thomsen_6.1%20Password%20Cracking%20Linux.pdf)

### [Lab Doc](https://github.com/dthomsen116/SEC-335/blob/main/LabDocs/6.1%20-%20Cracking%20Linux%20Passwords%20with%20JtR%20and%20Hashcat.pdf)

## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**
 
### [John the Ripper](https://manpages.ubuntu.com/manpages/focal/en/man8/john.8.html)

### [Helpful guide](https://erev0s.com/blog/cracking-etcshadow-john/)

### [sha512_crypt](https://passlib.readthedocs.io/en/stable/lib/passlib.hash.sha512_crypt.html)

### [Hashcat ManPage](https://manpages.org/hashcat)

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

- dump the last 3 entries in /etc/passwd file to the terminal using tail

- As root, dump the last 3 entries in the /etc/shadow file to the terminal using tail. 

- unshadow the shadow.txt then crack the new file using john. 

![image](https://user-images.githubusercontent.com/71229951/223596288-05da52b0-d2e8-4820-8e11-6fb4eb5bba48.png)


> ```
> john --wordlist=/usr/share/wordlists/rockyou.txt  unshadowed.txt 
> ```

- use python to crack the hashes then use hashcat




## Troubles Encountered
**List out any issues that were encountered while working on the assignment.**

- The VM that we had been using in class was running john was very slow

## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

 - Locally hosted VM. It took 15 minutes rather than 4 hours. 

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
