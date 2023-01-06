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

## Assign a domain with SSL (https://)

We want to assign a domain name and HTTPS certificate either using Lightsail `Domains & DNS` tab, or, in our case, using AWS Route 53 console:

1. Create a new [Route 53](https://us-east-1.console.aws.amazon.com/route53/v2/hostedzones) A record for the origin pointing to your static IP, for example: dev-origin.labs.<yourdomain>.com
2. Create a new [AWS Cloudfront distribution](https://us-east-1.console.aws.amazon.com/cloudfront/v3/home) following **[auth0 guidelines](https://auth0.com/docs/customize/custom-domains/self-managed-certificates/configure-aws-cloudfront-for-use-as-reverse-proxy)**:
   - The origin domain will be the one you just created and supports **only HTTP**
   - The default cache behavior should:
     - redirect HTTP to HTTPS and allow all HTTP headers (GET, POST, HEAD, DELETE, etc)
     - Cache and origin request settings -> Select `Use legacy cache settings`.
     - Cache Based on Selected Request Headers -> Select Whitelist
     - Whitelist Headers: `User-Agent`, `Authorization`, `Origin`, `Referer`, `Accept-Language`, and `Accept` headers.
     - Forward Cookies -> Select `All`
     - Query String Forwarding and Caching > Select `Forward all, cache based on all`
   - Add an alternate domain name, for example: dev.labs.<yourdomain>.com
   - Add a custom SSL certificate
3. Create a new Route 53 record but now as an A **alias** record that points to your new Cloudfront distribution

## Set up secrets, keys and other environment variables

1. Upload your `GOOGLE_APPLICATION_CREDENTIALS` json file to the server:
   ```bash
   scp -i ~/.ssh/LightsailKey.pem ~/Downloads/bigquery_key.json admin@<static-ip>:~/
   ```
2. Setup env variables as GitHub secrets, some can be repository secrets, others can be environment secrets, in this case `dev` environment. But you should define all this:
   - LIGHTSAIL_IP. `dev` environment secret, pointing to your <static-ip>
   - LIGHTSAIL_USER. `dev` environment secret
   - SSH_PRIVATE_KEY. This is probably a repository secret since all Lightsail instances share the same default SSH Key.
   - SESSION_SECRET. A random stream of characters
   - BASE_URL. The same domain you configured for CloudFront: dev.labs.<yourdomain>.com
   - AUTH0_CLIENT_ID
   - AUTH0_DOMAIN
   - AUTH0_CLIENT_SECRET
   - GOOGLE_APPLICATION_CREDENTIALS. Something like: /home/admin/bigquery_key.json
   - DB_URL. This one is a repository secret (available to all envs). It should have read access to your `prod` database, which we use to recreate the `dev` database on every merge.

## Setup the Lightsail instance

1. Now you can SSH into your server and do the initial setup:
   ```bash
   echo "*** Step: *** prepare to add new deb sources for postgres and node"
   sudo apt update
   sudo apt -y install gnupg2

   echo "*** Step: *** Install postgresql client"
   wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
   sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
   sudo apt update
   sudo apt -y install postgresql-client-12

   echo "*** Step: *** Install node"
   curl -fsSL https://deb.nodesource.com/setup_16.x | sudo bash -
   sudo apt -y install nodejs gcc g++ make

   echo "*** Step: *** Prepare ports"
   sudo apt install -y ufw
   sudo ufw allow 22
   sudo ufw allow 80
   sudo ufw allow 8080
   echo y | sudo ufw enable
   sudo ufw status

   echo "*** Step: *** install and configure nginx"
   sudo apt -y install nginx
   sudo rm /etc/nginx/sites-enabled/default
   ```
2. Add this new config for nginx at /etc/nginx/sites-enabled/default:
   ```
   server
   {
       listen 80 default_server;

       location / {
           proxy_pass http://localhost:3000;
       }
   }
   ```
3. Continue configuring the server:
   ```bash
   sudo service nginx restart

   echo "*** Step: *** Install database"
   sudo apt -y install postgresql-12
   sudo -u postgres psql -c "CREATE USER admin;"
   sudo -u postgres psql -c "ALTER USER admin WITH ENCRYPTED PASSWORD 'password';"
   sudo -u postgres psql -c "ALTER USER admin WITH SUPERUSER;"
   sudo -u postgres psql -c "CREATE DATABASE projectlab;"
   sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE projectlab TO admin;"

   echo "*** Step: *** Install pm2"
   sudo npm i --global pm2
   # next line generated running "pm2 startup"
   sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u admin --hp /home/admin
   ```
