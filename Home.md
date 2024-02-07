# Setup a Proxy
See the dedicated page [here](https://github.com/pyamsoft/tetherfi/wiki/Setup-A-Proxy)

# Known Not Working Apps
See the list of known apps [here](https://github.com/pyamsoft/tetherfi/wiki/Known-Not-Working)

# Capturing Developer Logs
To capture developer logs to help with crash reporting or debugging, see
[here](https://github.com/pyamsoft/tetherfi/wiki/Capturing-Developer-Logs)

# Find Current App Version
To view your current app version, see
[here](https://github.com/pyamsoft/tetherfi/wiki/Find-Current-App-Version)

# Make the Hotspot Run All the Time
If you run on an OS version that uses it's own "custom" battery management solution,
like Samsung for example, you should first "whitelist" the TetherFi app in the
"custom" solution (Samsung's "Never Sleep" for example), and then ALSO whitelist the
app in the normal Android OS by disabling Battery Optimization as below:

You need to disable Android OS Battery Optimization for the TetherFi app so
that the Hotspot service can run all the time (or restart itself if it is killed).
You can do this via the "Always Alive" option in the app, or via your device settings.

### Randomly Slow Performance

Your device may also be slowing down the Hotspot seemingly at random whenever TetherFi is
not the currently active app on screen. See [this issue](https://github.com/pyamsoft/tetherfi/issues/250)
for a potential cause and fix. Be sure to add the Quick Settings Tile!

Version 39 and above implement an Android Foreground Service and thus should not need the "Quick-Tile" 
or Battery Optimization work around to run reliably. Please ensure you are always on the latest version
of TetherFi! Thanks!

# FAQs

Some common or confusing issues:

[How to setup a Proxy Configuration Script on Windows](https://github.com/pyamsoft/tetherfi/issues/185)  
[My phone is slow and hot when running TetherFi](https://github.com/pyamsoft/tetherfi/issues/184)  
[How do I connect to the Hotspot on Windows?](https://github.com/pyamsoft/tetherfi/issues/125)  
[Buggy when switching VPN servers](https://github.com/pyamsoft/tetherfi/issues/190)  
[Are you sure you configured the proxy?](https://github.com/pyamsoft/tetherfi/issues/194)  
[Hotspot gets very slow sometimes](https://github.com/pyamsoft/tetherfi/issues/250)

# Community Documentation
Members of the community may have experienced your problem before. Browse the list of
[documentation issues](https://github.com/pyamsoft/tetherfi/issues?q=label%3Adocumentation)
to see if your problem has already been solved!