
# Technical details for an 'Encrypted Remote File System'


## Requirements:

 1. Multi platform support (at least Linux & MacOS).
 1. Collaboration and the ability to (easily) access the Encrypted Remote File System by multiple users at the same time.
 1. No Public Key Infrastructure. Everything to work by 'Deterministic Key Derivation'.
 1. Data to remain secure even if the server is compromised.
 1. Simple: '1 command' to set up and access an Encrypted Remote File System.
 1. Use existing tools and applications without any new development (beside a bash script).

## SSHFS:

Mounting remote file system is already possible by using SSHFS. SSHFS is an application that utilises FuSE over SSH. FuSE is a novel new feature of most OS that allow Users (without root/superuser privileges) to mount a file system and redirect all I/O operations to an application. SSHFS makes use of this new feature and handles all I/O requests. SSHFS then uses the existing SFTP (SSH) technology to forward the I/O requests to a remote server running OpenSSH.

SSHFS on its own is not sufficient. SSHFS encrypted the data in transit only and the data is decrypted on the server side. It would allow a rogue server operator to access the data.

## EncFS:

EncFS is a free FUSE-based cryptographic filesystem. It supports 'ad-hoc' growing.

## THC-RFS

THC-RFS makes use of both tools: EncFS and SSHFS. Firstly a SSHFS file system is mounted from a remote server and then EncFS is used to create an encrypted file system on top of the remotely mounted SSHFS file system.

The control flow of any access is: Userland -> Fuse -> Userland(EncFS) -> Fuse -> Userland(SSHFS) -> Network(SSH).

Please note that SSHFS is only used as a convenient transport mechanism to push the data to the server. Any clear-text protocol could be used instead without compromising the data-confidentiality (which is provided by EncFS). Thus SSHFS (unnecessarily) adds a second layer of data encrypted (transport).

## EncFS Security concerns:
There are some publicly discussed security concerns in regards to EncFS. In summary those are:

1. A rogue server operator can observe how many files a user creates and the size of each file. 
2. A rogue server operator can delete your data (for example by destroying the server).

None of these security concerns are relevant to us. THC-RFS's focus is on data confidentiality and a rogue server operator can not decrypt the data. EncFS in this respect is as secure as any other encrypted file system.





