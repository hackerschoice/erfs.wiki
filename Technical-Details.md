
# Technical details for an 'Encrypted Remote File Share'.

## Requirements:

 1. Data to remain secure if server is compromised. 
 2. Multi platform support (at least Linux & MacOS)
 3. Simple and '1 command' to set up and connect a secure remote file share.
 4. Use existing tools and applications without any new development (beside a bash script).

## SSHFS:

Mounting remote shares is already possible by using SSHFS. SSHFS is an application that utilises FuSE over SSH. FuSE is a novel new feature of most OS that allow Users (without root/superuser privileges) to mount a file system and redirect all I/O operations to an application. SSHFS makes use of this new feature and handles all I/O requests. SSHFS then uses the existing SFTP (SSH) technology to forward the I/O requests to a remote server running OpenSSH.

SSHFS on its own is not sufficient. SSHFS encrypted the data in transit only and the data is decrypted on the server side. It would allow a rogue server operator to access the data.

## EncFS:

EncFS is a free FUSE-based cryptographic filesystem. 


## EncFS Security concerns:
There are some publicly discussed security concerns in regards to EncFS. In summary those are:

1. A rogue server operator can observe how many files a user creates and the size of each file. 
2. A rogue server operator can delete your data (for example by destroying the server).

None of these security concerns are relevant to us. THC-RFS's focus is on data confidentiality and a rogue server operator can not decrypt the data. EncFS in this respect is as secure as any other encrypted file system.





