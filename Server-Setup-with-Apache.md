This page assumes that python 3.7 is already installed on the machine.

1. `sudo apt update`
1. Install apache:
   1. `sudo apt install apache2 apache2-dev`
1. Set up firewall
   * The purpose of the firewall is to ensure that the rasa and rasa actions endpoints are not accessible from outside.
   1. `sudo apt install ufw`
   1. `sudo ufw enable`
   1. `sudo ufw allow 'Apache'`. This allows apache to go through the firewall.
1. [Install mod_wsgi](https://modwsgi.readthedocs.io/en/master/user-guides/quick-installation-guide.html)
1. Copy the app data their respective locations:
   1. `sudo mv frontend /var/www/frontend`. Make sure to run this command in the right directory.
   1. `sudo mv frontend.conf /etc/apache2/frontend.conf`
1. Enable the page for apache:
   1. `sudo a2ensite frontend`
