`using TronSharp;`

`namespace TronSharpTest`
`{`
    `class Class1`
    `{`
        `public void GenerateAddress()`
        `{`
            `var key = TronECKey.GenerateKey(TronNetwork.MainNet);`
            `var address = key.GetPublicAddress();`
        `}`
    `}`
`}`