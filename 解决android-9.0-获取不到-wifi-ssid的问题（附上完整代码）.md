### References
1. [Android获取WIFI 的ssid 方法适配Android9.0](https://blog.csdn.net/Marvinhq/article/details/83957553)

2. [解决华为android 9.0获取不到 wifi ssid](https://www.jianshu.com/p/4fdfaf92de53)

虽然在[Android获取WIFI 的ssid 方法适配Android9.0](https://blog.csdn.net/Marvinhq/article/details/83957553)中提到在9.0上需要申请以下运行时权限
```java
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /> 
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```
但是如果使用[解决华为android 9.0获取不到 wifi ssid](https://www.jianshu.com/p/4fdfaf92de53)中提到的方法去获取SSID: 根据当前链接的wifi的networkId遍历当前的wifi列表从而取到wifi列表中的ssid，就无需在9.0上动态申请`ACCESS_FINE_LOCATION`和`ACCESS_COARSE_LOCATION`权限

**获取WIFI SSID完整代码**

```java
mWifiManager = (WifiManager) context.getApplicationContext().getSystemService(Context.WIFI_SERVICE);
        mConnectivityManager = (ConnectivityManager) 

public String getWifiName() {
        String ssId = "";
        if (Build.VERSION.SDK_INT == Build.VERSION_CODES.O_MR1) {
            ConnectivityManager cm = (ConnectivityManager) CleanApplication.getApp().getSystemService(Context.CONNECTIVITY_SERVICE);
            if (cm != null) {
                NetworkInfo networkInfo = cm.getActiveNetworkInfo();
                if (networkInfo != null) {
                    ssId = networkInfo.getExtraInfo();
                }
            }
        } else {
            WifiInfo wifiInfo = mWifiManager.getConnectionInfo();
            if (wifiInfo != null) {
                ssId = wifiInfo.getSSID();
            }
        }

        if (TextUtils.isEmpty(ssId) || TextUtils.equals(ssId, NONE)) {
            ssId = getSSIDByNetworkId();
        }

        if (!TextUtils.isEmpty(ssId)) {
            if (ssId.contains("\"")) {
                ssId = ssId.replace("\"", "");
            }
            if (ssId.length() > 18) {
                return ssId.substring(0, 15) + "...";
            }
        }
        return ssId;
    }

public String getSSIDByNetworkId() {
        String ssId = "";
        if (mWifiManager != null) {
            WifiInfo wifiInfo = mWifiManager.getConnectionInfo();
            int networkId = wifiInfo.getNetworkId();
            List<WifiConfiguration> wifiConfigurationList = mWifiManager.getConfiguredNetworks();
            for (WifiConfiguration configuration : wifiConfigurationList) {
                if (configuration.networkId == networkId) {
                    ssId = configuration.SSID;
                    break;
                }
            }
        }
        return ssId;
    }
```

**需要添加的权限如下**

```java
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE"/> 
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE"/>
```
