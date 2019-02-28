## Common case

### Android project specify keystore

```gradle
android {
    signingConfigs {
        debug_youtube {
            keyAlias '<Alias>'
            keyPassword '<alias-pass>'
            storeFile file('keystore/your_key.keystore')
            storePassword '<store-pass>'
        }
    }
    ...
}
```