On Windows, policies.json goes here:

C:\Program Files\Mozilla Firefox\distribution\policies.json


On Linux, policies.json goes here:
/etc/firefox/policies

The folder is firefox also on firefox-esr.

sudo mkdir -p firefox/policies
sudo cp /good-old-browser/policies.json /etc/firefox/policies/policies.json


Encode UTF-8.

