**Document Approvals**<br>
Document Owner: _@Black_Turtle on Telegram_ <br>
Document Creator/Editor: _@gordobtel on Telegram_ <br>

**Table of Contents**

[1. Introduction](#introduction)

[2. Hosting](#hosting)

[3. Turtle Network Node Setup -- Step 1](#turtle-network-node-setup-step-1)

[4. Turtle Network Node Setup -- Step 2](#turtle-network-node-setup-step-2)

[5. Turtle Network Node Upgrade](#turtle-network-node-upgrade)

[6. Other Useful Information](#other-useful-information)

[7. Video tutorial](#video)

Introduction
============

The following tutorial will show the full steps in setting-up a Linux
Full Node on the Turtle Network.

**Note:** All access to the VPS server securely done via port 22 (SSH).

**Hosting**
===========

1.  A Virtual Private Server (VPS) server is required with the following
    minimum specifications;

  Details                                   | Configuration
  ----------------------------------------- ----------------------
  **Operating System;**                     | Ubuntu 16.04 <br>
  **Hosting type**                          | VPS <br>
  \- CPU                                    1 CPU vCores <br>
  \- Memory                                 2 GB Memory <br>
  \- Storage                                50GB (SSD preferred) <br>
  **Configuration;**                        | Static IP Required                              
  **Access;**                               | Root access required <br>
  **TurtleNode (TN) required for a node**   | 1 000 TN <br>

2.  Fully patch the Operating System (OS): Login as 'root' and execute
    the following commands;

-   `sudo apt-get update` \# Fetches the list of available updates

-   `sudo apt-get upgrade` \# Strictly upgrades the current packages

-   Reboot

3.  Create a local App user with sudo rights (more secure than using
    root)

    -   Issue the following command: `adduser *username*` (replace
        username with the required username) & it will prompt to set a
        password.

    -   Add the new username into the sudo group with the following
        command:

        `usermod -aG sudo username` (replace username with the required
        username)

    -   logout as root.

**Turtle Network Node Setup -- Step 1**
=======================================

**Note:** All terminal sessions and commands from this point, will be
done with the new 'username' created in 2.3.

1.   Install the JRE 1.8 (64-bit version) with the following commands;

    -   `sudo add-apt-repository -y ppa:webupd8team/java`

    -   `sudo apt-get update`

    -   `sudo apt-get -y install oracle-java8-installer`

    -   **Note.** Oracle JRE 8 with 64-bit version is required

2.  Check the installation with the following command;

    -   `java -version` and the output should show the below & note that
        versions might differ;

> "java version \"1.8.0\_74\"
>
> Java(TM) SE Runtime Environment (build 1.8.0\_74-b02)
>
> Java HotSpot(TM) 64-Bit Server VM (build 25.74-b02, mixed mode)"

**Turtle Network Node Setup -- Step 2**
=======================================

**Note:** All terminal sessions and commands from this point, will be
done with the new 'username' created in 2.3.

**Link: Github:**
<https://github.com/BlackTurtle123/TurtleNetwork/releases>

**Link**: **Explorer**: https://explorer.blackturtle.eu

**Link:** **Gateway**: https://gateway.blackturtle.eu

**Link: Wallet:** https://turtlenetwork.blackturtle.eu <br>

**Link: Learn VI Editor basics:** https://www.howtogeek.com/102468/a-beginners-guide-to-editing-text-files-with-vi

1.  Create a working directory; `mkdir /opt/turtle`

2.  Work from this directory: `cd /opt/turtle`

3.  Get the required files & configuration;

    -   `sudo wget https://github.com/BlackTurtle123/Waves/releases/download/v0.10.10/TN-all-0.10.10.jar` (replace \*0.10.10.jar with the latest .jar version, currently last version, date 10/06/2018)

    -   `sudo wget https://github.com/BlackTurtle123/TurtleNetwork/releases/download/v0.10.8/TN-mainnet.conf`
        (replace \*0.10.8 with the latest version, currently last version, date 10/06/2018)

4.  Create a wallet on the Turtle Network;

    -   https://turtlenetwork.blackturtle.eu then create 'New Account'

    -   **Important**: Save your SEED & password securely and never
        loose.

    -   Login to your wallet and record the following;

        -   Wallet Address:

        -   Wallet Password:

        -   In Wallet, navigate to the 'Backup' item in the top-right
            section, click, then record your 'ENCODED SEED' which will be
            used later.

        -   Logout of wallet

5.  Edit the TN-mainnet.conf file in /opt/turtle;

    -   `vi /opt/turtle/TN-mainnet.conf`

    -   Change the following defaults;

        -   \# P2P Network settings section;

            -   remove the '\#' then change: node-name = \"My MAINNET
                node\" \--\> change to your custom node name

            -   remove the '\#' then change: declared-address =
                \"1.2.3.4:6868\" \--\> change to 'yourstaticip:6860

        -   \# Wallet settings section;

            -   change: password = \"ridetheTN!\" to your wallet
                password set in section 3.4

            -   remove the '\#' then change seed = \"\" to your ENCODED
                SEED noted in section 4.4.

6.  Start your node from /opt/turtle directory: `java -jar TN-all-0.10.10.jar TN-mainnet.conf` & let the blockchain download
    fully. <br>
 **PS**: you can run the java command in a tmux (http://manpages.ubuntu.com/manpages/xenial/man1/tmux.1.html) or screen (https://help.ubuntu.com/community/Screen) session.

7.  Browse to https://explorer.blackturtle.eu/peers & confirm your node is listed.

8.  Edit the TN-mainnet.conf file in /opt/turtle;

    -   \# Node\'s REST API settings section;

        -   enable = no \--\> change to 'yes'

        -   bind-address = \"127.0.0.1\" \--\> change to 0.0.0.0

        -   Restart your node

9.  Open http://yourserverip:6861 and can access Swagger to do the
    following;

    -   Encrypt your API key, do the following;

        -   Click on 'Utils' then \"/utils/hash/secure\"

        -   Insert your own 'custom api key' in the 'Value' section then
            click 'Try it Out'  

        -   Record your 'custom api key' and the 'hash' value which was generated by the previous
            command


10. Edit the TN-mainnet.conf file in /opt/turtle;

    -   \# Node\'s REST API settings section;

        -   api-key-hash =
            \"H6nsiifwYKYEx6YzYD7woP1XCn72RVvx6tC1zjjLXqsu\" \--\>
            replace with your own hash key noted in section 4.9.

        -   bind-address = \"0.0.0.0\" \--\> change to 127.0.0.1
            (meaning you can only access http://yourserverip:6861 from
            your own server

        -   Restart your node

        -   **Note:** Access from your own server in console: curl -i http://localhost:6861

11. Implement a Firewall using iptables (extra security).

    -   Insert the below data into an executable file called TN_firewall for ease-of-use, basic
        configuration below;
    -   Create file: `sudo touch TN_firewall`
    -   Execute using: `sudo ./TN_firewall`

***
```
#!/bin/sh
######################################
echo "*** Turtle Network Firewall ***"
######################################
#
###################
# Setting variables
###################
#
# Checking for iptables
#######################
IPTABLES=/sbin/iptables
#######################
#
echo "Checking for IPTABLES"

if ! [ -x $IPTABLES ] ; then
        echo
        echo "ERROR IN CONFIGURATION: IPTABLES doesn't exist or isn't executable!"
        exit 1
fi
#
#####################
echo "FLUSHING RULES"
#####################
$IPTABLES -P INPUT ACCEPT
$IPTABLES -P FORWARD ACCEPT
$IPTABLES -P OUTPUT ACCEPT

#######################
echo "INPUT CHAIN... "
#######################
$IPTABLES -A INPUT -m state --state RELATED,ESTABLISHED -j ACCEPT
$IPTABLES -A INPUT -m state --state NEW -m tcp -p tcp --dport 53 -j ACCEPT
$IPTABLES -A INPUT -m state --state NEW -m udp -p udp --dport 53 -j ACCEPT
$IPTABLES -A INPUT -p tcp -m tcp --dport 22 -j ACCEPT
$IPTABLES -A INPUT -p tcp -m tcp --dport 80 -j ACCEPT
$IPTABLES -A INPUT -p tcp -m tcp --dport 443 -j ACCEPT
$IPTABLES -A INPUT -p tcp -m tcp --dport 6860 -j ACCEPT
$IPTABLES -A INPUT -i lo -j ACCEPT
$IPTABLES -A INPUT -j DROP

###############################################
echo "*** Turtle Network Firewall Complete ***"
###############################################
```

***

**Note:** Port 80 uses a proxy to forward to port 6861

**Turtle Network Node Upgrade**
===============================

**Note:** All terminal sessions and commands from this point, will be
done with the new 'username' created in 2.3.

1.   Work from this directory: `cd /opt/turtle`;

2.  Backup your current TN-mainnet.conf and .jar file: `cp TN-mainnet.conf TN-mainnet.conf.backup` & do the same with the jar
    file

3.  Get the updated files & configuration (Latest releases: https://github.com/BlackTurtle123/TurtleNetwork/releases)

    -   `sudo wget https://github.com/BlackTurtle123/Waves/releases/download/v0.13.6/TN-all-0.13.6.jar` (replace *0.13.6.jar with the latest .jar version)

    -   `sudo wget https://github.com/BlackTurtle123/TurtleNetwork/releases/download/v0.13.6/TN-mainnet.conf` (replace *0.13.6 with the latest version)

        -   **Note.** Best to manually review for the changes in the
            TN-mainnet.conf than overwriting, as you would need to redo
            your custom settings

4.  Stop the node

    -   `jps -l` (list java processes)

    -   `kill -9 PID` (replace PID with your the required process number)

5.  Start the node with the new configuration files: `java -jar TN-all-0.13.6.jar TN-mainnet.conf` (replace TN-all-0.13.6.jar with the latest downloaded version)

**Other Useful Information**
===============================
1.   Review the node log: `tail -f /home/youruser/TN/log/TN.log` (replace 'youruser')
2.   Check if node has forged any blocks: `grep Forged and applied Block` /home/youruser/TN/log/TN.log (replace 'youruser')
3.   Turtle Node Reporting: http://statistics.blackturtle.eu/nodes

**Video**
===============================
[Tutorial on node setup](https://www.youtube.com/watch?v=G8ICWvelEys&feature=youtu.be&a=)