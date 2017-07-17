# Raspberry PI B+ Installation procedure VOIP

## Procedure only compatible with Rasbian (Wheezy). **Do not use** Rasbian (Jessy).

### Getting started

1. Once the operating system finishes loading, you will need to log in. *username:* **pi**, *password:* **raspberry**.

2. Open the terminal by holding down the keys [Crtl + Alt + T].

3. Copy and paste the following command into the terminal and press *enter* to run the command: `sudo ifconfig`, make a note of your ip address (inet addr).

4. Copy and paste the following command into the terminal and press *enter* to execute: `sudo raspi-config`

5. Select **expand filesystem**, then change **user password1**, finally set the right timezone **(Africa - Johannesburg)**.

6. Copy and paste the following to be able to connect remotely to the PI in the future: `sudo nano /etc/network/interfaces`

7. Once the file opens change the file where indicated to look like this (May look different based on your setup):

**auto lo**

**iface lo inet loopback**

**auto eth0**
 
**iface eth0 inet static** 

**address 192.168.1.123**
 
**netmask 255.255.255.0**
 
**gateway** `Your IP address`

**dns-nameservers 8.8.8.8**

**dns-nameservers 8.8.4.4**

8. Press `ctrl + x` to **save**. then `y` confirm changes

9. sudo reboot

10. You can now disconnect the screen and the keyboard.

### Connect remotely

1. Download an SSH client like [PuTTy](http://www.putty.org) and install it.

2. Start PuTTy and connect to the IP address of your Raspberry Pi (192.168.1.123).

3. Log in with the username “pi” and the password you set earlier.

### Connect remotely