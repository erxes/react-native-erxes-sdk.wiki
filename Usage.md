```javascript
import ErxesSdk from 'react-native-erxes-sdk';

export default class App extends Component {
  
  componentDidMount() {
    ErxesSdk.initSaas('testingbro', 'CRxbqw');
  }
  go = () => {
    ErxesSdk.start();
  };

  render() {
    return (
      <View style={styles.container}>
        <TouchableOpacity
          onPress={() => {
            this.go();
          }}>
          <Text style={styles.welcome}>Test it</Text>
        </TouchableOpacity>
      </View>
    );
  }
}
```