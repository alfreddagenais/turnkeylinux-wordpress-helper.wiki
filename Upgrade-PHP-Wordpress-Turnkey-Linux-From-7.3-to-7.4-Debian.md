I have an Issue with some plugin of my Wordpress and I need to upgrade the lasted version of PHP.

1) [Download the last Wordpress image](https://www.turnkeylinux.org/wordpress)

2) Install it

3) Login with SSH client: 
```
ssh root@12.34.56.789
```

4) Make sure your Debian server is having the latest packages by running the following command.
```
apt update
apt upgrade
```

5) Run the following commands to add Ondrej's packages to your sources so that you can easily install PHP 7.3 packages.
```
apt update && apt install -y apt-transport-https lsb-release ca-certificates

# Add Ondrej's GPG key to tell Debian you trust his packages.
wget -q https://packages.sury.org/php/apt.gpg -O- | apt-key add -

# Now add Ondrej's PHP packages to your sources.
echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | tee /etc/apt/sources.list.d/php.list

# Update your package list so you can install what you want later (doesn't update your packages themselves). apt update
```

6) <strike>Add PPA for PHP 7.4</strike>

<strike>Add the `ondrej/php` which has PHP 7.4 package and other required PHP extensions.</strike>

```
NO MORE NEEDED !!!!!!--- apt install software-properties-common
NO MORE NEEDED !!!!!!--- add-apt-repository ppa:ondrej/php
NO MORE NEEDED !!!!!!--- apt update
```

@JedMeister mention here we do not need any more this step
https://github.com/alfreddagenais/turnkeylinux-wordpress-helper/issues/1#issue-1113996185

This will create a [FrankenDebian](https://wiki.debian.org/DontBreakDebian#Don.27t_make_a_FrankenDebian) 


7) Replacing Apache + PHP 7.3 With Apache + PHP 7.4
The following commands are what I run to upgrade my Apache Wordpress Installation from PHP 7.3 to 7.4.

```
apt dist-upgrade -y

# Now update and upgrade to PHP 7.4
service apache2 stop

apt-get remove libapache2-mod-php7.3 -y && apt-get install libapache2-mod-php7.4 -y

apt-get remove php7.3-*
apt install php7.4-common php7.4-mysql php7.4-xml php7.4-xmlrpc php7.4-curl php7.4-gd php7.4-imagick php7.4-cli php7.4-dev php7.4-imap php7.4-mbstring php7.4-opcache php7.4-soap php7.4-zip php7.4-intl php7.4-bcmath -y

service apache2 start
```