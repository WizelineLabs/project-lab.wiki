We are using AWS Lightsail to deploy.

## Prepare Lightsail instance:

1. First, create a new Linux server instance using the latest Debian (11), you can start with the small one and see if it is enough.
2. Attach a static IP to the instance by going to the `Networking` tab of the AWS Lightsail console
3. You also probably need to restart the service after attaching the new static IP for it to take full effect
4. Download the default SSH credentials with which you can access the service:
   <img width="1244" alt="Screenshot 2023-01-05 at 15 07 20" src="https://user-images.githubusercontent.com/15214/210897869-6853789f-0ae3-4575-b903-09a8c05bdc2a.png">
5. Store and change permissions of the `pem` file you downloaded, so you can use it to connect to your new service.
   ```bash
   mv ~/Downloads/LightsailKey.pem ~/.ssh/
   chmod 400 ~/.ssh/LightsailKey.pem
   ssh -i ~/.ssh/LightsailKey.pem admin@<static-ip> # test your SSH key
   exit
   ```

## Setup the Lightsail instance

1. Now you can SSH into your server and do the initial setup:
   ```bash
   echo "*** Step: *** prepare to add new deb sources for postgres and node"
   sudo apt update
   sudo apt -y install gnupg2

   echo "*** Step: *** Install postgresql client"
   ls
   wget https://dev.mysql.com/get/mysql-apt-config_0.8.22-1_all.deb
   sudo dpkg -i mysql-apt-config_0.8.22-1_all.deb
   TODO

   echo "*** Step: *** Install node"
   curl -fsSL https://deb.nodesource.com/setup_16.x | sudo bash -
   sudo apt -y install nodejs gcc g++ make

   echo "*** Step: *** Prepare ports"
   sudo apt install -y ufw
   sudo ufw allow 22
   sudo ufw allow 80
   sudo ufw allow 443
   echo y | sudo ufw enable
   sudo ufw status

   echo "*** Step: *** install and configure webserver"
   TODO
   ```
2. Add this config for webserver at TODO:
   ```
   TODO
   ```
3. Continue configuring the server:
   ```bash
   sudo service nginx restart

   echo "*** Step: *** Install database"
   TODO

   echo "*** Step: *** Install pm2"
   sudo npm i --global pm2
   # next line generated running "pm2 startup"
   sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u admin --hp /home/admin
   ```
