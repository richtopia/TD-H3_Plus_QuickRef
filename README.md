# TD-H3_Plus_QuickRef
Quick reference for the TIDRADIO TD-H3 Plus



## Basic Operation

### Setting "Privacy" Codes (DTS/CTCSS)

With a given channel/frequency selected on the radio, menu > Program Channel > RX Sub-Audio > Alter. Repeat for TX Sub-Audio.

This will only impact the currently selected channel.

As far as I can tell, these radios don't have custom code numbers as found in most FRS radios. You must cross reference the with the FRS radio's code for the real tone/code. (I know the manual lists codes in a table in the Appendix but I cannot find how to set using that code numbering system anywhere)
https://www.k0tfu.org/deep-dives/frs-gmrs-privacy-codes-demystified

### Copying a "Privacy" Code from another radio

Menu > Scan > SEEK (tone type). I haven't used this myself so I don't know exactly how to use it, but I assume it is how you can quickly find how another radio is set. Very useful with FRS radios that use their own numbering system.

One-Touch Frequency Search (Fast Copy) If you need to match someone's frequency and privacy tone:

- Long-press 1.
- Have the other person transmit.
- The screen will show the captured frequency and DCS/CTCSS tone.
- Press MENU to save it to a channel.

## Radio Configuration (HAM/GMRS/NORMAL)

While TIDRADIO sells GMRS and HAM variants of this radio, on my device I cannot find any HW distinction. I suspect the only difference is the SW config and maybe the antenna included in the kit.

You can switch the radio by pressing Star & PPT 1 (the large and topmost transmit button) when turning on the radio. The options are HAM, GMRS, and NORMAL (unlocked). Unlocked allows overriding settings on any frequency as far as I can tell. If this doesn't work update the firmware, apparently this was introduced after initial release.

## Firmware update

I did it with USB-C. I followed a YouTube video but don't have the link handy. It was pretty simple. Again, you have to download the FW flashing software from the TIDRADIO website by providing an email along with the actual FW image. Most recent FW is 1.0.47 as of 2026-07-13. 

## Programming

### TIDRADIO Windows SW with Cable
Software from TIDRADIO: https://cdn.shopify.com/s/files/1/0096/6479/0607/files/TIDRadioCPS_20260429.zip?v=1777448320
It looks like they update every couple of months. They don't link the files on their website but rather ask for your email then send a link. No registration required. 

Even though I installed this software I wasn't able to get it to connect to my radio via USB-C. It might require a Kenwood programming cable (not sure).

### CHIRP with Cable

Possible although I haven't done it. Again, it might need the kenwood cable. 

As discussed here https://wrck692.net/radios/tidradio-td-h3-plus-gmrs/: 

CHIRP: There is an [experimental driver](https://chirpmyradio.com/issues/11968) for the TD-H3 Plus available as a test module. See [Loading Test Modules](https://chirpmyradio.com/projects/chirp/wiki/LoadingTestModules) for how to install it. As of 2026-02-26, the driver has some minor bugs and omissions, and it's unclear exactly which firmware version(s) the memory layout targets—there are known differences between firmware versions. There hasn't been much movement on the driver in a while, so I plan to take a closer look at some point.

### Web interface via Bluetooth

Again, I'm stealing this verbage from here https://wrck692.net/radios/tidradio-td-h3-plus-gmrs/: 

- Long-press MENU to turn Bluetooth on (a BT icon appears on the screen).
- Download the Odmaster App (iOS/Android).
- Do not pair the radio in your phone's system Bluetooth settings. Leave Bluetooth enabled on your phone, then open the Odmaster app and pair from within the app.
- Select the "TD-H3 Plus GMRS" model to read, edit, and write settings wirelessly.


### Copy programming between radios in the field wirelessly

https://www.m7spi.co.uk/tidradio-td-h3-wireless-channel-setting-files-transfer-between-two-td-h3-radios/

–  Switch off both radios.
–  Hold the lower side button and power on the radio.
–  You’ll see “Wireless Copy” pop up.
–  Do the same for both radios.
–  Press the lower side button on the Sending Radio.