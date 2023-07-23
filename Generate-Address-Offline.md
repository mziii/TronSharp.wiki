To simply generate a key and a public address follow these:
```c#
using TronSharp;

var key = TronECKey.GenerateKey(TronNetwork.MainNet);
var address = key.GetPublicAddress();
```