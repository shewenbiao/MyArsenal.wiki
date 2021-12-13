### Step 1: Goto your Android sdk folder -> platform tools and copy the whole path

For example: C:\Program Files (x86)\Android\android-sdk\platform-tools

**Tips：** 如果已经全局配置adb路径，则忽略该步骤。

### Step 2: Goto command prompt or Android studio terminal

windows users:  cd C:\Program Files (x86)\Android\android-sdk\platform-tools

Mac Users:  cd /Users/<username>/Library/Android/sdk/platform-tools

and press enter

**Tips：** 如果已经全局配置adb路径，则无需进入adb所在目录。

### Step 3: Connect your device & system with same wifi.

### Step 4: Type `adb tcpip 5555` and press Enter.

**注意：** 需要先使用数据线连接，否则会提示：error: no devices/emulators found。如果连接了数据线，则会有成功提示：restarting in TCP mode port: 5555

### Step 5: Type `adb connect x.x.x.x:5555`, replacing the x.x.x.x with your phone IP address.

**Find out phone IP address：**

Settings -> About phone -> Status (some phones may be vary)

**Tips:** 断开连接可使用` adb disconnect x.x.x.x:5555 `(x.x.x.x是手机ip地址） 或者使用 `adb disconnect`。

**注意：** 如果手机和电脑的WiFi不是一个的话，会断开连接。再次使用同一wifi后，会自动重新连接（前提是没有通过` adb disconnect x.x.x.x:5555 `(x.x.x.x是手机ip地址） 或者使用 `adb disconnect`）。断开连接和重新连接有一定的延迟。

### Step 6: 断开数据线

**Note:** In case that you connect more than one device, disconnect other phones except the one you need to connect.
￼