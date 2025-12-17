Welcome to the Orthanc-full-installation wiki!

Orthanc Ubuntu server with Plugins install 

# Create CT DNS 8.8.8.8

# Update Ubuntu 
     apt update && apt upgrade -y
# Add user
     sudo adduser tsegman
# Add user to root privileges 
     sudo adduser tsegman sudo
# Switch user
     sudo su - tsegman
# Reboot to take effect 
     sudo reboot
# install Orthanc and dependencies 
     sudo apt install orthanc
#
     sudo apt install orthanc-dicomweb
#
     sudo apt install orthanc-gdcm
#
     sudo apt install orthanc-imagej
#
     sudo apt install orthanc-mysql
#
     sudo apt install orthanc-postgresql
#
     sudo apt install orthanc-python
#
     sudo apt install orthanc-webviewer
#
     sudo apt install orthanc-wsi
# Commands to start,stop and restart 

     sudo service orthanc start
     sudo service orthanc stop
     sudo service orthanc restart
# Changes inside configuration file
     
     sudo nano /etc/orthanc/orthanc.json

# Βρες 
    "RemoteAccessAllowed" : false, 
#και καντο true και

# "DicomModalities" : {

    "DR" : [ "DRPC", "192.168.0.122", 11112 ]

# Restart service
    sudo service orthanc restart
# install Orthanc explorer 2

    sudo wget -O libOrthancExplorer2.so https://orthanc.uclouvain.be/downloads/linux-standard-base/orthanc-explorer-2/mainline/libOrthancExplorer2.so
#
    sudo mv libOrthancExplorer2.so /usr/share/orthanc/plugins/
#
    sudo service orthanc restart

#
    sudo nano /etc/orthanc/credentials.json

# Σβήνεις τα πάντα και paste

{
  /**
   * Sensitive configuration options. This file must *not* be
   * publicly-readable. It must only be readable by the users that run
   * the "orthanc" service.
   **/

  // The list of the registered users. Because Orthanc uses HTTP
  // Basic Authentication, the passwords are stored as plain text.
  "RegisteredUsers" : {
     "tsegman" : "280783"
  }
}


#
    sudo nano /etc/orthanc/orthanc.json

# Στο τέλος paste:

"OrthancExplorer2" : {
  "Enable": true,
  "IsDefaultOrthancUI": true  // Set to true to replace the old UI at the main URL (e.g., http://your-ip:8042/)
},
#
    sudo systemctl restart orthanc
# install OHIF Viewer
    sudo wget https://orthanc.uclouvain.be/downloads/linux-standard-base/orthanc-ohif/1.7/libOrthancOHIF.so --output-document /usr/share/orthanc/plugins/libOrthancOHIF.so
#
    sudo systemctl restart Orthanc

# Με την εντολή μέσα στο console του container βλέπεις  τον διαθέσιμο χώρο

     df -h 