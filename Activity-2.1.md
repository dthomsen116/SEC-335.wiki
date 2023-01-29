# Thomsen Tech Journal

## Stated Goal of the Assignment

In this activity you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living-off-the-land techniques" and then by adding tools to the mix.  You may work with your teammates to come up with the solution but you will execute the solution in your own environment and submit your own results as deliverables.


## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**

Listed below. Steps described include the commands used as well as the descriptions. 

**Basic Commands included:**

- `ping`

- `fping`

- `nmap`

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1. The first step was simply to do a Wireshark scan and show the ping request and reply

(The next few are single line bash scripts, so I will include the command as well as all the descriptions for tags.)

2. **"Write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt."**

Command: `for ip in $($seq 2 50); do ping -c 1 10.0.5.$ip| grep "64 bytes from"|cut -d " " -f 4 | cut -d ":" -f 1 ; done >> sweep.txt`

Tags:

- `for ip in $($seq 2 50);`

> used to make the range and variable to use in the ping command

- `do ping -c 1 10.0.5.$ip`

> `-c 1` makes it only ping once (simply done for efficiency, and ease)

> `10.0.5.$ip` replaces the $ip with the number in the sequence from above. 

- `| grep "64 bytes from" | cut -d " " -f 4 | cut -d ":" -f 1 ` is all used to format the response from the previous ping

> grep looks for the "64 bytes from" then uses the cut command to properly format the response so it is just a list of IPs.

> cut -d is what defines the delimiter in the argument which in this case is both " " and ":"

> cut -f is the field or what object of the selected response you are altering. In the first cut, the IP is the 4th object whereas in the second part, it is the first and only object.

- `done >> sweep.txt` simply saves the output and prints it to a .txt file. 

![image](https://user-images.githubusercontent.com/71229951/215336792-ccf67373-4593-413f-8412-875a26c7845e.png)

3. **"Do the same thing with fping"**

Command: `fping -s -g 10.0.5.2 10.0.5.50 -r 1 | grep "alive" >> sweep2.txt`

Tags:

- `fping -s`

> used to format the output of the function

- `-g 10.0.5.2 10.0.5.50`

> "generate" your host / host range


- `-r 1`

> sets the retry limit, the same as `-c 1` for ping


![image](https://user-images.githubusercontent.com/71229951/215337590-4c8998d2-f6da-4e36-8ecb-185e4e8a22a9.png)

![image](https://user-images.githubusercontent.com/71229951/215337600-ff5f7665-b6d5-4744-9e66-1a092c45fc22.png)

4. **"Do the same thing with Nmap"**

Command: `nmap -sn 10.0.5.2-50 | grep for | cut -d ' ' -f 5 > sweep3.txt`

Tags:

- `-sn`

> This is not a port scan but rather a "ping-scan" and will only print hosts that responded

![image](https://user-images.githubusercontent.com/71229951/215338133-a1313eae-511f-4d5e-9d0c-a2a95f406de9.png)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

_**SOURCES:**_

 - [PING](https://linux.die.net/man/8/ping)

 - [FPING](https://linux.die.net/man/8/fping)

 - [NMAP](https://linux.die.net/man/1/nmap)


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
