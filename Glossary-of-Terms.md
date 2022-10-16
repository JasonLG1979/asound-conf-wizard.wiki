### PCM: The Playback or Capture Device
`asound-conf-wizard` supports `hw` (Hardware), `hdmi` (HDMI), and `iec958` (Digital / S/PDIF) Devices for Playback and Capture, although not all devices are Software mixable or have their own mixer builtin. Devices that are not Software mixable and lack a builtin mixer can not be concurrently accessed. Basically what that means is that only one application at a time can send audio to the Device at a time.

`hw` Devices have the best chance of being Software mixable and should generally be preferred.
### FORMATS: The Formats that the Device supports
`asound-conf-wizard` supports the Formats supported by `dmix` and `dsnoop`, which are `U8` and depending on the platform either the `LE` or `BE` varants of `S16`, `S24_3`, `S24` and `S32`. All other Formats are ignored.

It's generally advised to pick the highest Format your Device supports to allow for more headroom for Software volume control and the Dithering of lossy Audio.
### RATES: The Sampling Rates that the Device supports
This can be any number of Sampling Rates in `[8000 - 768000]`

It's generally advised to pick a Sampling Rate that is the closest to the Sampling Rate of the Audio you usually listen to.

Up/Down sampling **NEVER** results in higher Audio fidelity then the original Sampling Rate of the Audio Source.
### CHANNELS: The Channel Counts that the Device supports
This can be any number of Channel Counts in `[1 - 255]`
### BUFFER TIME MS: The Buffer size of the in milliseconds
This can be any number of milliseconds in `[5 - 500]`

For applications that are not latency sensitive, like general Playback and unmonitored Capture, it's generally advised to pick the largest buffer you can. A small Buffer will consume more CPU cycles and can cause Audio dropouts and glitches.
### Sample Rate Converters
Sample Rate Converters are subjective. One person may not be able to tell the difference between then and another may at least *think* they can.

Sample Rate Converters will **NEVER** improve Audio fidelity, but they are a necessary evil that allows Devices to play Audio that they normally would not be able to. If the source matches the Devices configuration the Sample Rate Converter is bypassed.

The default ALSA Sample Rate Converter is pretty poor. You can install Higher Quality Converters on Debian based Systems with:
```
sudo apt update && sudo apt install -y --no-install-recommends libasound2-plugins
```  