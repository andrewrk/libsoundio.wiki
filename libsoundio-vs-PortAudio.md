## Benefits of libsoundio over PortAudio:
 * Supports PulseAudio backend.
 * Supports Dummy backend, guaranteed to work even if computer has no sound card.
 * Supports channel layouts (also known as channel maps), important for surround sound applications.
 * Exposes both device id and friendly name. id you could save in a config file because it persists between devices becoming plugged and unplugged, while friendly name is suitable for exposing to users.
 * Callback function provides `frame_count_min` and `frame_count_max` to optimally leverage fixed-buffer backends such as JACK and CoreAudio, as well as flexible buffer backends such as ALSA and PulseAudio.
 * Errors are communicated via meaningful return codes, not logging to stdio.
 * Exposes extra API that is only available on some backends. For example you
   can provide application name and stream names which is used by JACK and
   PulseAudio.
 * Meticulously checks all return codes and memory allocations and uses meaningful error codes. Meanwhile, PortAudio is a [mess](https://gist.github.com/andrewrk/7b7207f9c8efefbdbcbd).
 * Ability to monitor devices and get an event when available devices change.
 * Ability to get an event when the backend is disconnected, for example when the JACK server or PulseAudio server shuts down.
 * Ability to connect to multiple backends at once. For example you could have an ALSA device open and a JACK device open at the same time.
 * Does not have code for deprecated backends such as OSS, DirectSound, asihpi, wdmks, wmme.

## Benefits of PortAudio over libsoundio:
 * Supports ASIO backend. The libsoundio project believes that WASAPI is a suitable replacement for ASIO.
 * Has a built in sample rate converter. This feature is out of scope for libsoundio.
 * Supports older versions of Windows than Windows 7.