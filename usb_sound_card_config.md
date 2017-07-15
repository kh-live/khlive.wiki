# USB sound card configuration

_This procedure describes Alsa sound system configuration._

**This procedure leads to the sound card crashing after around 5 minutes to 45 minutes of streaming if USB is left at 2.0 when using asterisk. See workarounds at end of procedure. If you are using the simplified installation procedure (no voip) then you are fine.**

**If you hear cracking noises or tics etc… try moving the card away from the PI using an extension (especially if you use a wifi dongle).**

Tested with "041e:30d3 Creative Technology, Ltd Sound Blaster Play!" sound card.

1. Add user asterisk to audio group

`sudo usermod -a -G audio asterisk`

2. Edit Alsa sound config file by copying and pasting into the terminal `sudo nano /etc/asound.conf`

Once the file is open copy and paste the following block of code into the file:

`pcm.card0 {
   type hw
        card 1
        nonblock 1
}
pcm.dmix0 {
    type dmix
    ipc_key 34521
    slave {
        pcm "card0"
    }
}
pcm.asym0 {
    type asym
    playback{
        pcm "dmix0"
        }
    capture{
        pcm "card0"
        }
}
pcm.!default {
    type plug
    slave {
        pcm "asym0"
        }
}
ctl.!default {
    type hw
    card 1
}`

3. Reboot, then you can make adjustments to sound levels with

`sudo alsamixer`

4. Finally connect on kh-live and on configuration page change:

- a. **VOIP install:** "Audio device" to **Alsa**.
- b. **Direct input hw:** "left" to **default** then click save and “overwrite config”.
- c.  On _congregation settings_ make sure “account type” is set to **direct input** and save.

5. `sudo service asterisk restart`

## No Voip install

1. Add user asterisk to audio group

`sudo usermod -a -G audio asterisk`

2. Edit Alsa sound config file by copying and pasting into the terminal `sudo nano /etc/asound.conf`

Once the file is open copy and paste the following block of code into the file:

`pcm.card0 {
   type hw
        card 1
        nonblock 1
}
pcm.dsnoop0 {
 type dsnoop
ipc_key 5978293
    slave {
        pcm "card0"
    }
}
pcm.dmix0 {
    type dmix
    ipc_key 34521
    slave {
        pcm "card0"
    }
}
pcm.asym0 {
    type asym
    playback{
        pcm "dmix0"
        }
    capture{
        pcm "dsnoop0"
        }
}
pcm.!default {
    type plug
    slave {
        pcm "asym0"
        }
}
ctl.!default {
    type hw
    card 1
}`

3. Reboot, then you can make adjustments to sound levels with

`sudo alsamixer`

4. Finally connect on kh-live and on configuration page change:

- a. **Server state:** to **production no voip**.
- b. **Audio device:** to **none** then click save and “overwrite config”.
- c.  On _congregation settings_ make sure “account type” is set to **direct stream** and save.

5. `sudo service asterisk restart`

### Workaround

_Limit usb stack speed to USB1. Works with : 0d8c:013c C-Media Electronics, Inc. CM108 Audio Controller and
1908:2070 GEMBIRD_

1. edit bootcmd file `sudo nano /boot/cmdline.txt`

Once the file is open 

add `dwc_otg.speed=1 smsc95xx.turbo_mode=N` at the end of the first line

2. reboot
















