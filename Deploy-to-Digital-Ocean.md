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
1. Go back to root _fsadmin@BgAppDroplet:~$_ with `cd`
1. Restart service to apply changes `sudo service ssh restart` 
1. Close connection/logout with `exit` until you see _Connection to 000.000.00.00 closed._
1. Test if you can still login to root `ssh root@000.00.00.00` should see Permission denied

## Install Node and NPM in Digital Ocean
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Install nodesource `curl -sL https://deb.nodesource.com/setup_10.x -o nodesource_setup.sh`
1. Install node `sudo apt-get install -y nodejs`
1. Install nginx `sudo apt-get install nginx` 
   1. Go to root `cd` to _fsadmin@BgAppDroplet:~$_
   1. Go to folder `cd /etc/nginx/sites-available`
   1. Open default file `sudo vim default`
   1. Press `i` to edit file
   1. Replace code block location with
```javascript
      location /api { // this /api route can be changed
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
       }
```
## Used for socket.io Chats
```javascript
      location /socket.io/ {
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "Upgrade";
            proxy_set_header Host $host;`
            proxy_pass http://localhost:8080/socket.io/;
        }
```
   1. Press `ESC` to exit edit mode
   1. Type `:wq` then `Enter` to save and quit
   1. Test if the file works `sudo nginx -t`
   1. Restart to apply changes `sudo systemctl restart nginx`
   1. Go back to root _fsadmin@BgAppDroplet:~$_ with `cd`

## Add Git Project to Digital Ocean
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Clone git to folder `git clone https://github.com/ZennaLiang/TheBoardgameApp-API.git`
   + OR with project name `git clone https://github.com/ZennaLiang/TheBoardgameApp-API.git BGProject`
   + Otherwise, the folder will be TheBoardgameApp-API
1. Check if the TheBoardgameApp-API is in root folder `ls`
1. Go into TheBoardgameApp-API folder `cd TheBoardgameApp-API`
1. Add missing .env file `sudo touch .env`
1. Edit .env file `sudo vim .env`
   1. Copy and paste from project .env to this file adding _NODE_ENV=production_
      ```javascript
      MONGO_URI=mongodb+srv://BgAdmin:yourPassword@boardgameappapi-okyjw.mongodb.net/boardgameappapi?retryWrites=truenodeAPI?retryWrites=true
      PORT=8080
      JWT_SECRET=4YOURSECRETKEY
      CLIENT_URL=http://localhost:3000
      NODE_ENV=production   
      REACT_APP_GOOGLE_CLIENT_ID=yourCLientId.apps.googleusercontent.com
      ```   
   1. Press `ESC` to exit edit mode
   1. Type `:wq` then `Enter` to save and quit
1. Install npm packages in folder TheBoardgameApp-API `npm install`
1. Install pm2 in folder TheBoardgameApp-API `sudo npm install pm2 -g`
   + Pm2 will auto-restart app whenever the app crashes or changes are made - ensure the server runs all the time

## Run/Start Server
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Go into TheBoardgameApp-API folder `cd TheBoardgameApp-API`
1. Start server **Option 1** `pm2 start app.js`
1. Start server **Option 2** `pm2 startup systemd` 
   1. Set startup script `sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u bgadmin --hp /home/bgadmin`
1. Check if it's running in the chrome browser `000.00.00.00/posts` 

## ADD MongoDB to Digital Ocean
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Go into TheBoardgameApp-API folder `cd TheBoardgameApp-API`
1. Update packages `sudo apt update`
1. Install mongoDB `sudo apt install -y mongodb`
1. **Start Server** `sudo systemctl start mongodb`
   + To **Restart** server `sudo systemctl restart mongodb`
1. Check if it's running `sudo systemctl status mongodb`
   + Should see Active: active (running) since......
1. Enable auto-start mongo w server `sudo systemctl enable mongodb` 
   + By default it is enabled
   + To **Disable** auto-start `sudo systemctl disable mongodb`
1. Switch MongoDB storage from MLab to Digital Ocean
   1. Go to mongo `mongo`
   1. Check what database you have in DO `show dbs`
   1. Switch to use your own db `use BoardgameAppAPI` // check name of db in mlab
   1. Exit mongo `CTRL + c`
1. Update .env to use DO's database
   1. Open .env file `sudo vim .env`
   1. Change `MONGO_URI` to `MONGO_URI=mongodb://127.0.0.1:27017/BoardgameAppAPI`
   1. Press `ESC` to exit edit mode
   1. Type `:wq` then `Enter` to save and quit
1. Restart pm2 to apply changes `pm2 restart app.js`
1. Start npm `pm2 start npm -- start`
1. Check if it's running in the chrome browser `000.00.00.00/posts` 
   + Should be empty since we're using a new database

## Update App From Github to Digital Ocean
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Go into TheBoardgameApp-API folder `cd TheBoardgameApp-API`
1. Pull the updated file from github `git pull`
1. Download npm packages `npm i`
1. Restart pm2 to apply changes `pm2 restart app.js`


## Update Database on Digital Ocean
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Go to Mongo `mongo`
1. Show databases on mongo `show dbs`
1. Choose which database to use `use dbName`
1. Show collections in db `show collections`
1. Display formatted data in the collection `db.collectionName.find().pretty()`
1. Update a field on a record `db.collectionName.update({_id: ObjectId("1234")}, {$set: {fieldName: "updatedField"}})`

## Secure the Website
1. Install & Configure
```
 sudo add-apt-repository ppa:certbot/certbot
 sudo apt install python3-certbot-nginx
 sudo nano /etc/nginx/sites-available/default
```
1. Change domains to your own `server_name example.com www.example.com;`
1. Make sure it is working `sudo nginx -t`
1. Run `sudo systemctl reload nginx`
1. Change Firewall Permissions
 `sudo ufw allow 'Nginx Full'`
 `sudo ufw delete allow 'Nginx HTTP'`
/newline##This command is required to allow ssh connection if ufw is enabled.
 `sudo ufw allow 22/tcp`
1. Create SSL Certificate(valid 3 months)
 `sudo certbot --nginx -d example.com -d www.example.com`
1. Verify certificate by renewal
 `sudo certbot renew --dry-run`  








