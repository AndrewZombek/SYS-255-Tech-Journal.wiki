In this lab I installed Apache on the Linux web server and configured the firewall to allow web traffic.

# Steps performed:

Installed Apache:

sudo dnf install httpd

Started and enabled Apache:

sudo systemctl start httpd
sudo systemctl enable httpd

Opened the firewall for HTTP:

sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload

Verified the web server by browsing to the server IP.

# Result:
Apache successfully served the default test page and the firewall allowed HTTP traffic.