# Install google api on server (Raspberry pi) #
```
sudo apt-get update
sudo apt-get upgrade
pip install --upgrade google-api-python-client
```

# Create directory on server to store API related items #
```
mkdir google_api
```

# Transfer client secret #
> Write up on how to generate client secret, and what it is

From MobaXTerm or cmd prompt:
```
cd <Dropbox sub folder>\iot\tools
scp client_secret.json pi@pwt.skyhawk.ninja:google_api
```