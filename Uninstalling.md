# Uninstall Engintron
Login as root user in your server using an SSH connection and execute the following commands:

_$ cd /  
$ bash engintron.sh remove_

This process will completely uninstall Engintron, as well as all configuration files, including the WHM app dashboard.

It will also revert your system back to its previous state.

To be more exact, the only thing that is reverted is the Apache HTTP port, which will switch from 8080 back to 80. If for some reason this fails, open up WHM and navigate to "Tweak Settings", then look up Apache's HTTP port field and change it from 0.0.0.0:8080 to 0.0.0.0:80. Hit save and then restart Apache from within WHM.