Even though rippling-cli does not currently support MacOS specific features like a menu bar item, it is possible to achieve something very similar by utilizing [SwiftBar](https://swiftbar.app).

![image](https://github.com/user-attachments/assets/b3e0b2ef-62f1-4e48-a79c-fee0c8372c6e)


### 1. Install swiftbar
```brew install swiftbar```
### 2. Open swiftbar and define a plugin folder

### 3. Create a `rippling.1m.bash` file in that plugin folder with the following content
```bash
#!/bin/bash

# <swiftbar.hideAbout>true</swiftbar.hideAbout>
# <swiftbar.hideRunInTerminal>true</swiftbar.hideRunInTerminal>
# <swiftbar.hideLastUpdated>false</swiftbar.hideLastUpdated>
# <swiftbar.hideDisablePlugin>true</swiftbar.hideDisablePlugin>
# <swiftbar.hideSwiftBar>false</swiftbar.hideSwiftBar>

STATUS=$(rippling-cli status  -c 2>&1)

if [[ $STATUS == "Clocked out" ]]; then
    echo "⏹️ ${STATUS}"
    echo "---"
    echo "▶️ clock in | bash=rippling-cli terminal=false param1=clock-in refresh=true"
elif [[ $STATUS == "Break since"* ]]; then
    echo "⏸️ ${STATUS}"
    echo "---"
    echo "▶️ end break | bash=rippling-cli terminal=false param1=end-break refresh=true"
elif [[ $STATUS == "Working for"* ]]; then
    echo "▶️ ${STATUS}"
    echo "---"
    echo "⏸️ start break | bash=rippling-cli terminal=false param1=start-break refresh=true"
    echo "⏹️ clock out | bash=rippling-cli terminal=false param1=clock-out refresh=true"
else
    echo "⚠️ something went wrong"
    echo "---"
    echo "${STATUS}"
    echo "↗️ goto instructions | href=https://github.com/mkon/rippling-cli?tab=readme-ov-file#usage"
    echo "🔄 refresh | refresh=true"
fi
```

### 5. Install the rippling-cli
```cargo install --git https://github.com/mkon/rippling-cli.git```

It might be necessary to add `$HOME/.cargo/bin` to your $PATH so you can run binaries installed via cargo.

### 6. Authenticate the rippling-cli

- login to rippling on the browser
- ensure that mfa is enabled on your account
- open the browser devtools, go to application -> local storage, extract the access-token
- run ```rippling-cli configure access-token <your-access-token>``` in your terminal

### 7. Use Rippling through the mac status bar

You should now see your current clock-in status in the status bar of your mac (being refreshed every minute) with context menu items to clock in/out and starting/stopping a break.