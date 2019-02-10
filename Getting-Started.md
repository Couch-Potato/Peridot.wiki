First lets create our default HTTP Server address. Open "peridentConf.pcs" and lets get editing.

# Editing web server information
Below is the first line you will see in a fresh install of Peridot.
`PeridotHttpServer peridot = new PeridotHttpServer("public_html",80);`
The "public_html" folder is your web root folder (Everything inside of it is visible from the web.)
We recommend that you don't change it.

# Creating a virtual web host
A virtual web host is a host, that can only be accessed from a specific domain- and not an IP Address. These are easily able to be configured to allow only certain credentials or certain IPs or even blacklist IPs to do so, follow the following tutorial

## Initial host creation
`CustomEndpoint endpoint = new CustomEndpoint("directory", "test.example.com", 81);`
Whereas directory is the directory that the server uses, "test.example.com" is the domain the server listens on, and "81" is the port to listen on.

## Add Blacklisted IPs
If you want your server to be LAN Only, block the default gateway by adding the following line
`endpoint.IPBlacklist.Add("192.168.1.1");`
whereas "192.168.1.1" is the default gateway of your server.

## Add a IP Whitelist
If you want your server to ONLY be accessible from the outside add your default gateway by adding the following line
`endpoint.IPWhitelist.Add("192.168.1.1");`
whereas "192.168.1.1" is the default gateway of your server.

## Require Credentials
If you want your server to require credentials on the virtual host then add the following:
`endpoint.UserCredentials.Add(new AuthCredentials("username","password"));`
Whereas the username is your.. username, and your password is your well- password.

## Wrap up
Finally we want our endpoint to be added to our peridot server we do:
`peridot.createCustomEndpoint(endpoint);`
