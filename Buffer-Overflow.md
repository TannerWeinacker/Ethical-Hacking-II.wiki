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
Using the byte results from the script, we will use the following command to obtain the offset.
`msf-patter_offset -l 5900 -q +7433467`
### Overwriting EIP
Finding the offset will result in a number that can be used to multiply the "A" overflow without breaking the program.  
In this particular case, we will be using 1753
### Finding bad characters
`!mona find -s "\xff\xe4" -m bertdll.dll`
### Creating a breakpoint
### Changing the EIP
### Creating a nop sled and a reverse shell
### Foothold achieved