# AWS EC2 File Upload Project

## What I did
I created an HTML file on my laptop, uploaded it to an AWS EC2 server using SCP, and hosted it as a webpage.

## Tools used
- AWS EC2
- Ubuntu
- SCP
- NGINX

## Steps followed
1. Created a local HTML file
2. Uploaded it using SCP
3. Connected to the server
4. Moved the file into `/var/www/html`
5. Opened the webpage in the browser

## Commands used

```bash
scp -i mykey.pem about.html.txt ubuntu@16.171.1.103:/home/ubuntu/
cd /home/ubuntu
sudo mv about.html.txt /var/www/html/
```

## Screenshot

![Project Output](output.png)