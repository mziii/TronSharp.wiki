Add the using:
`using TronSharp;`
Then:
`var key = TronECKey.GenerateKey(TronNetwork.MainNet);`
`var address = key.GetPublicAddress();`