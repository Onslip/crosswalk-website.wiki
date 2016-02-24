Crosswalk Lite disable some features on Crosswalk for size reducing purpose:

| Feature                             | Description                    | Reduced size (arm) |
| ----------------------------------- |:------------------------------:|:-------------------|
| ICU                                 | Replace with Java              |  3.5M  |
| Minimum_Resources                   | Remove useless resources       |  212K  |
| use_optimize_for_size_compile_option| Change building some flags     |  677K  |
| LZMA compressing                    | Disabled                       |  6M    |
| WebRTC                              | Disabled                       |  1832K |
| XSLT                                | Disabled                       |  92K   |
| WebP                                | Disabled                       |  96K   |
| ANGLE                               | Disabled                       |  140K  |
| QUIC protocol                       | Disabled                       |  176K  |
| Sync Compositor                     | Disabled                       |  28K   |
| Built-in Extensions                 | Disabled                       |  40K   |
| Devtools                            | Defaultly enabled              |  424K  |
| Web Video                           | Defaultly enabled              |  180K  |
| Web Audio                           | Defaultly enabled              |  300K  |
| Speech                              | Disabled                       |  120K  |
| Web Notifications                   | Disabled                       |  68K   |
| Web CL                              | Disabled                       |  44K   |
| Indexed DB                          | Disabled                       |  230K  |
| Web Accessibility                   | Disabled                       |  72K   |
| Geolocation & Geofencing            | Disabled                       |  26K   |
| Web Bluetooth                       | Disabled                       |  20K   |
| Web Database                        | Disabled                       |  38K   |
| Web MIDI                            | Disabled                       |  26K   |
| Plugin                              | Disabled                       |  440K   |

For Crosswalk Lite 10, refer to the legacy document [[Crosswalk-Lite-10-Disabled-Feature-List]] 