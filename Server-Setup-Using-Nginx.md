# General Architecture

This deployment uses Nginx as a reverse proxy. All incoming traffic on port 80 is delegated by Nginx to the relevant internal server.

As for the core architecture of the simulated patient chatbot, there are three main components:
- A react frontend, the component with which the user directly interacts.
- A flask API executing custom logic.
- The RASA API, which consists of two separate servers:
  - Chatbot Server: Accepts user messages and returns bot responses, started by `rasa run --enable-api`
  - Action Server: Handles custom actions, for example generating the score, started by `rasa run actions`

The react frontend is served as static HTML/JS/CSS. The other components all run as separate HTTP servers.
All three internal servers (Flask API, Chatbot Server and Action Server) have their own systemd service that handles their execution as a background process.

The following routes are defined in `/etc/nginx/sites-available/frontend.nginx`:
- `/app/` --> Flask API.
- `/` --> The static content located in `/var/www/html/static`. 
- `/socket.io/` --> Socket.io custom connector that is part of the chatbot server. Allows the react frontend to speak to the chatbot. 

# Miscellaneous Notes

Great care has to be taken with socket.io because it may fail silently.
In particular: when connecting through the JavaScript client, adding sub-paths like `www.example.com/subpath` will result in the client connecting to the `subpath` namespace. The connection itself will most likely succeed, but all messages sent will not be seen by the server, as its not listening on the `subpath` namespace. However, because the connection got established, no error message will be displayed.