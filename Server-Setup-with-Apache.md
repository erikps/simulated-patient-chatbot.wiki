1. `sudo apt update`
1. Install apache:
   1. `sudo apt install apache2 apache2-dev`
1. Set up firewall
   * The purpose of the firewall is to ensure that the rasa and rasa actions endpoints are not accessible from outside.
   1. `sudo apt install ufw`
   1. `sudo ufw enable`
   1. `sudo ufw allow 'Apache'` This allows apache to 
1. [Install mod_wsgi](https://modwsgi.readthedocs.io/en/master/user-guides/quick-installation-guide.html)


