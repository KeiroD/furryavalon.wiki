This is the install process for setting up QWebIRC immediately, on Ubuntu.

As root:

apt-get install python-simplejson python2.7-dev gcc openjdk-7-jdk python python-twisted python-twisted-bin python-twisted-core python-twisted-runner python-twisted-names python-twisted-mail python-twisted-words python-twisted-web python-zope.interface python-openssl mercurial

Then:

adduser usernamehere

Follow the prompts provided by that command. Never, **_ever_** run QWebIRC as root!

Then:

su usernamehere

cd /home/usernamehere

Finally:

hg clone http://hg.qwebirc.org/qwebirc/ directorynamehere

For our specific configuration, we can do:

hg clone http://hg.qwebirc.org/qwebirc/ webchat

cd webchat/

cp config.py.example config.py

nano config.py

Or, for faster roll-out, use the configuration we supply to you, but note that this is very specific to FurryAvalon. In addition, if you are linking to FurryAvalon IRC, you MUST get the configuration from Keiro to allow the Webchat to pass the IP of the user to your server.

Note: For upgrades to the QWebIRC infrastructure, we do:

hg pull

hg up

To be able to redirect port 80 traffic to port 9090, we do the following, as root:

iptables -t nat -I PREROUTING --src 0/0 --dst iphere -p tcp --dport 80 -j REDIRECT --to-ports 9090

iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j REDIRECT --to-port 9090

iptables-save

You will then have port 80 traffic transparently redirected to port 9090 on the server itself, so that users do not need to remember how to prepend the port number.

To generate an SSL certificate in SSH, do the following:

openssl genrsa -des3 -out server.key 2048

Follow prompts.

openssl req -new -key server.key -out server.csr

then:

nano server.csr

Copy/pasta the CSR and provide to SSL provider.

Wait for SSL certificate.

Finally, do the following:

cat ca.crt >> server.crt

Then when that's done, do:

./run.py --no-daemon -C /home/user/webchat/ssl/example.crt -k /home/derp/webchat/ssl/example.key

When you've verified that QWebIRC is running with SSL successfully, remove the --no-daemon variable to have it run in the background.