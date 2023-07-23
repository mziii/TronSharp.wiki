```c#
using TronSharp;
using System.Threading.Tasks;
using Google.Protobuf;
using Microsoft.Extensions.Options;

namespace TronSharpTest
{
    class Class1
    {
        private readonly ITronClient _client;
        public Class1(ITronClient client)
        {
            _client = client;
        }

        public async Task TransferAsync()
        {
            var privateKey = "8e812436a0e3323166e1f0e8ba79e19e217b2c4a53c970d4cca0cfb1078979df";
            var fromAddress = "TNDTGoJ3dDvEmNHPCit9UUJVqFswaY7yvC";

            var contractAddress = "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t"; //USDT Contract Address
            var to = "TGehVcNhud84JDCGrNHKVz9jEAVKUpbuiv";
            var amount = 10; //USDT Amount
            var contractClient = tronClient.GetTRC20Contract();

            var result = await contractClient.TransferAsync(contractAddress, fromAddress, privateKey, to, amount, string.Empty);
        }
    }
}
```
