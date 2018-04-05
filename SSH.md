# open Git Shell

### 1. ssh-keygen.exe -t rsa -b 4096 -C "info@edv-fair.de"   
Generating public/private rsa key pair.   
Enter file in which to save the key (/c/Users/Michael/.ssh/id_rsa):   
Enter passphrase (empty for no passphrase):   
Enter same passphrase again:   
Your identification has been saved in /c/Users/Michael/.ssh/id_rsa.   
Your public key has been saved in /c/Users/Michael/.ssh/id_rsa.pub.   
The key fingerprint is:   
SHA256:gUWz6kU9YwRMgc6cxTlovfAOb1Ub1U4q8NN6ELa1OKM info@edv-fair.de   
The key's randomart image is:
+---[RSA 4096]----+
|       OB+.  ... |
|      =oB=. = . o|
|     =.=+o== O = |
|      *ooo.o@ + .|
|      .+S. . B   |
|     . .+ E . .  |
|      ..     .   |
|                 |
|                 |
+----[SHA256]-----+   



### 2. ssh-add -l 4096 SHA256:gUWz6kU9YwRMgc6cxTlovfAOb1Ub1U4q8NN6ELa1OKM /c/Users/Michael/.ssh/id_rsa (RSA)   
### 3. add your public key into your github settings
# test your Access   
### 4. ssh -T git@github.com   
Hi _MichaelFritsch_! You've successfully authenticated, but GitHub does not provide shell access.