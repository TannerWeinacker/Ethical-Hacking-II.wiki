# Overview


## The Process
### Finding the vulnerability
After hosting the vulnerability bert, we will use nmap to scan the network to find the port to exploit bert.
(Nmap image)
### Finding the byte count
In this step, we will need to find the byte count that it takes to break the vulnerability
We are running a script called "fuzzer", and fuzzer will overload the buffer of bert with "A"'s to give us the number of bytes that it takes to break bert.
(Image)
### Finding the offset

### Overwriting EIP
### Finding bad characters
### Creating a breakpoint
### Changing the EIP
### Creating a nop sled and a reverse shell
### Foothold achieved