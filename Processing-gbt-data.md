# Dealing with GBT Data  
This page is to tell you how to back up telescope data, convert it to .fits files, and get it onto CITA's computers.
  
  
## Signing In  
The work is almost all done on 'beef' one of the computers at GBT.  
To get onto beef, open a terminal and type in:  

```bash
ssh xxxxx@ssh.gb.nrao.edu  
# where 'xxxxx' is your GBT username. Then:  
ssh beef
```  
  
  
## One-time Setup  
For the code to work correctly, you need some things set up when you log in. Do not change the '.bashrc' file in your home folder, it is not actually there. Anything you want to change should be done in '.bash_profile'.

This is very simple. Copy what is in my '.bash_profile' and my 'config/lcalinbashrc' into an equivalent location in your home folder. Note that my 'config/lcalinbashrc' and 'config/kiyobashrc' are the exact same, so choose which you want and you don't have to change it.  
  
  
## Setup When Logging in Every Time  
Hi there.  