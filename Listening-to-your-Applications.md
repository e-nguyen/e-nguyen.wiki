# Configuring Audio Servers

In general, E-Nguyen can always play audio from a sound server.  The sound server is what multiplexes the playback of multiple user applications so that your music player doesn't block your web browser from playing sound.

Sound servers should present a "monitor" interface so that applications that want to observe what is being played can do so without directly affecting that application;  this is how live streaming and E-Nguyen etc work.  You may have to create or enable a monitor via configuration.

Sound servers usually strive to achieve low power consumption but at the cost of increased latency.  E-Nguyen greatly prefers to observe sound data in much smaller chunks so that it can buffer nearer to real-time.  To fix problems such as stuttering, lag & poor synchronization, or poor startup experience, tweaking your sound server may remedy the situation.

## PulseAudio

PulseAudio typically talks to the Alsa kernel module, meaning the daemon is basically in user space.  You can restart it without privileges:

```
pulseaudio -k
pulseaudio --start
```

Configurations for users will be located in `~/.config/pulse/default.pa`.  This file may not be populated.  Check in `/etc/pulse/default.pa` etc to find your system configuration (and use this as a working base).

The default configuration will already load the `module-alsa-card` and so we will just add a small snippet to change to a polling instead of time-based scheduler and to cause players to deliver data in much smaller chunks to PA, who can then deliver it to us in much smaller chunks.

The configurations ending in `.pa` are just a list of CLI style commands like what you type in a terminal.

Append to your configuration:
```
# My System Config Customization Block
unload-module module-alsa-card
load-module module-alsa-card device_id="0" name="pci-0000_00_1f.3" card_name="alsa_card.pci-0000_00_1f.3" namereg_fail=false tsched=no fixed_latency_range=no ignore_dB=no deferred_volume=yes use_ucm=yes card_properties="module-udev-detect.discovered=1" fragments="4" fragment_size="256"
```

Restart the server as shown earlier and test that applications can still play sound.  Get involved if you find an improvement!