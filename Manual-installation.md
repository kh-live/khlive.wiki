# Raspberry PI B+ Installation procedure VOIP

## Procedure only compatible with Rasbian (Wheezy). **Do not use** Rasbian (Jessy).

1. Once the operating system finishes loading, you will need to log in. *username:* **pi**, *password:* **raspberry**.

2. Open the terminal by holding down the keys [Crtl + Alt + T].

3. Copy and paste the following command into the terminal and press *enter* to execute: `sudo raspi-config`

4. Select **expand filesystem**, then change **user password1**, finally set the right timezone **(Africa - Johannesburg)**.

5. Copy and paste the following to be able to connect remotely to the PI in the future: `sudo nano /etc/network/interfaces`

6. Once the file opens change the file where indicated to look like this (May look different based on your setup):

**auto lo**

**iface lo inet loopback**

**auto eth0**
 
**iface eth0 inet static** 

**address 192.168.1.123**
 
**netmask 255.255.255.0**
 
**gateway** `Your IP address`

**dns-nameservers 8.8.8.8**

**dns-nameservers 8.8.4.4**

7. Press `ctrl + x` to **save**. then `y` confirm changes

8. sudo reboot

9. You can now disconnect the screen and the keyboard.