## Initial Login

**Droplet Name:** BgAppDroplet   
**IP Address:** 000.00.00.00   
**Username:** root   
**Password:** defaultDOpassword   

- Login to root   `ssh root@000.00.00.00`  
   // continue = yes   
   // root@000.00.00.00's password: defaultDOpassword  
   // change UNIX password = newDOpassword 

**Droplet Name:** BgAppDroplet   
**IP Address:** 000.00.00.00   
**Username:** root   
**Password:** newDOpassword   

## Add a New User with Admin Privileges 
- Add new user _fsadmin_   `adduser fsadmin`   
   // enter password, full name   

- Try log into fsadmin to see if it works with `sudo su fsadmin` should see fsadmin@BgAppDroplet     
- Go back out `exit` back to root@BgAppDroplet:~#  

- Login as admin user `usermod -aG sudo fsadmin`
- Add fsadmin to sudo user list `sudo su fsadmin`
- Close connection/logout with `exit` `exit` `exit` until you see _Connection to 000.000.00.00 closed._


## Remove Root User
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Open file `sudo vim /etc/ssh/sshd_config`
1. Press `i` to edit file
1. Under _# Authentication:_ change PermitRootLogin no
1. Press `ESC` to exit edit mode
1. Type `:wq` then `Enter` to save and quit
1. Go back to root _fsadmin@BgAppDroplet:~$_ with `exit`
1. Restart service to apply changes `sudo service ssh restart`   
