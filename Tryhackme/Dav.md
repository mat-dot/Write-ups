## Dav Write-up

Here is the complete walkthrough of the machine Dav from tryhackme. You can access the challenge here: https://tryhackme.com/room/bsidesgtdav

Description: boot2root machine for FIT and bsides guatemala CTF

I started running a simple nmap scan: 

    nmap 10.65.140.160

with that i found just one port open:                                        

    PORT   STATE SERVICE                                                                                                                          
    80/tcp open  http

accessing the ip via firefox i see an apache default page and i run ffuf for directory fuzzing.                                              

    ffuf -u http://10.65.140.160//FUZZ -w /usr/share/wordlists/seclists/Discovery/Web-Content/raft-medium-directories.txt 

<img width="1026" height="44" alt="image" src="https://github.com/user-attachments/assets/bbfdfe7a-4249-46d4-8f85-01f068cc8dce" />

i found 1 interesting endpoint: webdav                                                                                                            
going there, it requires an username and password to login

after searching about webdav i discovered some credentials to test. I tested webdav:webdav, dav:dav, httpuser:httpuser and then finally wampp:xampp worked.

in webdav there was a a file: `passwd.dav` containing the user wampp and it's hashed password in APR1-MD5.

<img width="531" height="223" alt="image" src="https://github.com/user-attachments/assets/f08c2739-5b63-488e-bb25-dd2dd5674de1" />                                                                                                                                                

Uploading a backdoor using curl i could have access to the system:                                                                                        

<img width="937" height="185" alt="image" src="https://github.com/user-attachments/assets/163f3e05-1937-47a7-a92e-6baef5a7bc3f" />

then i upload a web shell,
established a listener using `nc -lvnp 4444` and uploaded the shell pointing to my ip and port

<img width="751" height="191" alt="image" src="https://github.com/user-attachments/assets/64927995-67d4-41bb-9637-8eb14d803cb5" />

i got the reverse shell and upgraded it with `python -c 'import pty; pty.spawn("/bin/bash")'`.                                                                                                                                                      
going to /home i could find the directory of the user merlin and got the first flag `user.txt`

running `sudo -l` i could find that i have access to run `/bin/cat` as sudo, so:
`sudo /bin/cat /root/root.txt` and i got the root flag 



## What was learned:
More than consolidating the usage of tools like nmap, ffuf and upload vulnerabilities(`--upload-file` flag with curl), i learned that excessive permissions should never be given to random users. Always follow the Least Privilege Principle.
