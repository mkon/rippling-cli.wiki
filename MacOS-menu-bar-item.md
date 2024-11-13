Even tho rippling-cli does not currently support MacOS specific features like a menu bar item, it is possible to achieve something very similar by utilizing [SwiftBar](https://swiftbar.app).

Simply add this plugin and name it `rippling.1m.bash`:

```bash
#!/bin/bash

# <swiftbar.hideAbout>true</swiftbar.hideAbout>
# <swiftbar.hideRunInTerminal>true</swiftbar.hideRunInTerminal>
# <swiftbar.hideLastUpdated>false</swiftbar.hideLastUpdated>
# <swiftbar.hideDisablePlugin>true</swiftbar.hideDisablePlugin>
# <swiftbar.hideSwiftBar>false</swiftbar.hideSwiftBar>

rippling-cli status -c
echo "---"
echo "clock-in | bash=rippling-cli terminal=false param1=clock-in refresh=true"
echo "clock-out | bash=rippling-cli terminal=false param1=clock-out refresh=true"
echo "start-break | bash=rippling-cli terminal=false param1=start-break refresh=true"
echo "end-break | bash=rippling-cli terminal=false param1=end-break refresh=true"
```