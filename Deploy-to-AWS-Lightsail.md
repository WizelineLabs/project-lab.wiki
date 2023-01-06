We are using AWS Lightsail to deploy.

## Prepare Lightsail instance:

1. First, create a new Linux server instance using the latest Debian (11), you can start with the small one and see if it is enough.
2. Attach a static ip to the instance by going to the `Networking` tab of the AWS Lightsail console
3. Download the default SSH creadentials with which you can access the service:
   <img width="1244" alt="Screenshot 2023-01-05 at 15 07 20" src="https://user-images.githubusercontent.com/15214/210897869-6853789f-0ae3-4575-b903-09a8c05bdc2a.png">
4. Store and change permissions of the `pem` file you downloaded, so you can use it to connect to your new service.
   ```bash
   mv ~/Downloads/LightsailKey.pem ~/.ssh/
   chmod 400 ~/.ssh/LightsailKey.pem
   ssh -i ~/.ssh/LightsailKey.pem admin@<static-ip> # test your SSH key
   exit
   ```
4. Assign a domain name and HTTPS certificate either using Lightsail `Domains & DNS` tab, or, in our case, using AWS Route 53 console:
   1. Create a new [Route 53 record](https://us-east-1.console.aws.amazon.com/route53/v2/hostedzones) for the origin pointing to you static IP, for example: dev-origin.labs.<yourdomain>.com
   2. Create a new [AWS Cloudfront distribution](https://us-east-1.console.aws.amazon.com/cloudfront/v3/home):
      - The origin domain will be the one you just created and supports **only HTTP**
      - The default cache behaviour should redirect HTTP to HTTPS and allow all HTTP headers (GET, POST, HEAD, DELETE, etc)
      - Add an alternate domain name, for example: dev.labs.<yourdomain>.com
      - Add a custom SSL certificate