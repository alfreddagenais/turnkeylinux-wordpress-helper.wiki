I have an Issue with some plugin of my Wordpress and I need to upgrade the lasted version of PHP.

1) [Download the last Wordpress image](https://www.turnkeylinux.org/wordpress)

2) Install it

3) Login with SSH client: 
```
ssh root@12.34.56.789
```

4) Run the following commands to add Ondrej's packages to your sources so that you can easily install PHP 7.3 packages.
```
apt update && apt install -y apt-transport-https lsb-release ca-certificates

# Add Ondrej's GPG key to tell Debian you trust his packages.
wget -q https://packages.sury.org/php/apt.gpg -O- | apt-key add -

# Now add Ondrej's PHP packages to your sources.
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list

# Update your package list so you can install what you want later (doesn't update your packages themselves). apt update
```

5) Replacing Apache + PHP 7.0 With Apache + PHP 7.3
The following commands are what I run to upgrade my Apache Wordpress Installation from PHP 7.0 to 7.3.

```
sudo apt dist-upgrade -y

# Now update and upgrade to PHP 7.3
service apache2 stop

apt-get remove libapache2-mod-php7.0 -y && apt-get install libapache2-mod-php7.3 -y

apt-get remove php7.0-*
apt-get install php7.3-mysql php7.3-bcmath php7.3-zip php7.3-curl php7.3-mbstring php7.3-gd -y

service apache2 start
```