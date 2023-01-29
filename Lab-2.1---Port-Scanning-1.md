# Thomsen Tech Journal

## Stated Goal of the Assignment

You will not always have tools on target, so a few other methods using native commands will also be introduced.


## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**

Listed below. Steps described include the commands used as well as the descriptions. 

- `nmap`

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1. On the Kali Box, open wire shark and execute an echo command to capture and tear down the TCP handshake.

> Done simply by opening a Wireshark capture with a filter for port 80/tcp.

> Then executing `bash -c "echo >/dev/tcp/[ip]/80"`

2. The next step was to expand on this command by scaling it up. The first step was to create a list of target hosts (mytargets.txt) to scan, as well as a list of ports to scan (mytcppports.txt). Then using a bash script that was provided, the goal was to enhance it and execute it on the targets.

![image](https://user-images.githubusercontent.com/71229951/215354525-b33348a1-f3d2-4bd6-a201-b477ed37f40b.png)

3. The next portion of the lab goes over NMAP and important tags and commands for NMAP. All of these are listed in the [#useful-commands](https://github.com/dthomsen116/SEC-335/wiki/Lab-2.1---Port-Scanning-1/#useful-commands)

> The file /dev/tcp/[host]/[port] is handled by bash exclusively, so you wont be able to see it in the kernel. Bash handels all its operations within the file /dev/tcp/[host]/[port] and writing to the file allows a TCP connection.

> Source: https://andreafortuna.org/2021/03/06/some-useful-tips-about-dev-tcp/#references




## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

- Had problems regarding syntax

- Had problems regarding tags

> Both syntax and tag issues were related. Common issue was improper tag/variable placement. 

- Had problems fine-tuning the sweep.txt files

> ran into issues with the cut command where the ip list would return perfectly _except for a small colon after the ips..._ (i.e. `10.0.5.16:` )

## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

Much of these were solved simply through the man pages cited, as well as trial and error. The colon issue was resolved simply with an additional cut command.

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
