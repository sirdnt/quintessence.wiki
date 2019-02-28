## Generate keystore
### Show keystore infomation

```bash
keytool -list -v -keystore <keystore path> -alias <alias_name> -storepass <password> -keypass <alias-password>
```
Usual command get android default keystore  
```bash
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

### Generate keystore
```bash
keytool -genkey -v -keystore my-release-key.keystore -alias alias_name -keyalg RSA -keysize 2048 -validity 10000
```