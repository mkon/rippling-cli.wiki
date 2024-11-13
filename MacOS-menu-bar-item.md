Even though rippling-cli does not currently support MacOS specific features like a menu bar item, it is possible to achieve something very similar by utilizing [SwiftBar](https://swiftbar.app).

### 1. Install swiftbar
```
brew install swiftbar
```
### 2. Open swiftbar and define a plugin folder

### 3. Create a `rippling.1m.bash` file in that plugin folder with the following content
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

### 4. Use Rippling in the status bar

Assuming you have the rippling-cli installed, in your path, and you are authenticated you should now see your current clock-in status in the status bar of your mac (being refreshed every minute) with context menu items to clock in/out and starting/stopping a break.