```c#
using TronSharp;

var key = TronECKey.GenerateKey(TronNetwork.MainNet);
var address = key.GetPublicAddress();
```