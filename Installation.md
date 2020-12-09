# react-native-erxes-sdk

`$ npm install react-native-erxes-sdk --save` 
or
`$ yarn add react-native-erxes-sdk`

### Mostly automatic installation

`$ react-native link react-native-erxes-sdk`

## iOS installation
```podfile
use_frameworks!

pod 'SDWebImage', :modular_headers => true
pod 'MaterialComponents',:modular_headers => true
```

-  use use_frameworks! in podfile
-  disable Flipper in podfile.


## Open source
```javascript
import ErxesSdk from 'react-native-erxes-sdk';

ErxesSdk.init('https://example', 'brandCode');

//then start erxes
ErxesSdk.start();
```



## Saas
```javascript
import ErxesSdk from 'react-native-erxes-sdk';

ErxesSdk.initSaas('companyName', 'brandCode');

//then start erxes
ErxesSdk.start(); 
```
 
