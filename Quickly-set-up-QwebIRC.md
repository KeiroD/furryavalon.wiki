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