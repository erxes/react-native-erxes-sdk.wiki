# react-native-erxes-sdk

`$ npm install react-native-erxes-library --save` 
or
`$ yarn add react-native-erxes-library`

### Mostly automatic installation

`$ react-native link react-native-erxes-library`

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
ErxesLibrary.init('https://example', 'brandCode');

//then start erxes
ErxesLibrary.start();
```



## Saas
```javascript
ErxesLibrary.initSaas('companyName', 'brandCode');

//then start erxes
ErxesLibrary.start(); 
```
 
