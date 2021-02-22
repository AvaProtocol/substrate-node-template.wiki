# 前置条件
完成substrate node template编译
https://github.com/Forgelabs/substrate-node-template/wiki/%E7%BC%96%E8%AF%91%E5%B9%B6%E8%BF%90%E8%A1%8Csubstrate-node-template%E5%B7%A5%E7%A8%8B

# 生成节点key
参与区块链的节点需要自己的key，我们接下来要跑两个节点，需要生成两个key。

先将subkey这个工具安装到系统里
```
cargo install --force subkey --git https://github.com/paritytech/substrate --version 2.0.0 --locked
```

为第一个节点生成生成sr25519和ed25519的key
```
subkey generate --scheme sr25519
Secret phrase `infant salmon buzz patrol maple subject turtle cute legend song vital leisure` is account:
  Secret seed:      0xa2b0200f9666b743402289ca4f7e79c9a4a52ce129365578521b0b75396bd242
  Public key (hex): 0x0a11c9bcc81f8bd314e80bc51cbfacf30eaeb57e863196a79cccdc8bf4750d21
  Account ID:       0x0a11c9bcc81f8bd314e80bc51cbfacf30eaeb57e863196a79cccdc8bf4750d21
  SS58 Address:     5CHucvTwrPg8L2tjneVoemApqXcUaEdUDsCEPyE7aDwrtR8D

subkey inspect --scheme ed25519 "infant salmon buzz patrol maple subject turtle cute legend song vital leisure"
Secret phrase `infant salmon buzz patrol maple subject turtle cute legend song vital leisure` is account:
  Secret seed:      0xa2b0200f9666b743402289ca4f7e79c9a4a52ce129365578521b0b75396bd242
  Public key (hex): 0x1a0e2bf1e0195a1f5396c5fd209a620a48fe90f6f336d89c89405a0183a857a3
  Account ID:       0x1a0e2bf1e0195a1f5396c5fd209a620a48fe90f6f336d89c89405a0183a857a3
  SS58 Address:     5CesK3uTmn4NGfD3oyGBd1jrp4EfRyYdtqL3ERe9SXv8jUHb
```

第二个节点同理
```
subkey generate --scheme sr25519
Secret phrase `paper next author index wedding frost voice mention fetch waste march tilt` is account:
  Secret seed:      0x4846fedafeed0cf307da3e2b5dfa61415009b239119242006fc8c0972dde64b0
  Public key (hex): 0x74cca68a32156615a5923c67024db70da5e7ed36e70c8cd5bcf3556df152bb6d
  Account ID:       0x74cca68a32156615a5923c67024db70da5e7ed36e70c8cd5bcf3556df152bb6d
  SS58 Address:     5EhrCtDaQRYjVbLi7BafbGpFqcMhjZJdu8eW8gy6VRXh6HDp

subkey inspect --scheme ed25519 "paper next author index wedding frost voice mention fetch waste march tilt"
  Secret seed:      0x4846fedafeed0cf307da3e2b5dfa61415009b239119242006fc8c0972dde64b0
  Public key (hex): 0x0fe9065f6450c5501df3efa6b13958949cb4b81a2147d68c14ad25366be1ccb4
  Account ID:       0x0fe9065f6450c5501df3efa6b13958949cb4b81a2147d68c14ad25366be1ccb4
  SS58 Address:     5CRZoFgJs4zLzCCAGoCUUs2MRmuD5BKAh17pWtb62LMoCi9h
```

# 创建自定义链规范
与其完全从头编写我们的链规范，不如对我们以前使用的进行一些修改。首先，我们需要将本地的链规范导出到名为的文件中 customSpec.json。
```
# Export the local chainspec to json
./target/release/node-template build-spec --disable-default-bootnode --chain local > customSpec.json
2020-05-28 13:29:05 Building chain spec
```
文件类似这样
```
{
  //-- snip --
  "genesis": {
    "runtime": {
      "system": {
        "changesTrieConfig": null
        //-- snip --
      },
      "palletAura": {
        "authorities": [
          "5FfBQ3kwXrbdyoqLPvcXRp7ikWydXawpNs2Ceu3WwFdhZ8W4",
          "5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty"
        ]
      },
      "palletGrandpa": {
        "authorities": [
          [
            "5G9NWJ5P9uk7am24yCKeLZJqXWW6hjuMyRJDmw4ofqxG8Js2",
            1
          ],
          [
            "5GoNkf6WdbxCFnPdAnYYQyCjAKPJgLNxXwPjwTh6DGg6gN3E",
            1
          ]
        ]
      },
      //-- snip --
    }
  }
}
```
我们需要做的就是将列出的授权地址（当前为Alice和Bob）更改为在上一步中生成的我们自己的地址。

将sr25519地址填入palletAura字段，将ed25519地址填入palletGrandpa部分。
```
"authorities": [
   "5CHucvTwrPg8L2tjneVoemApqXcUaEdUDsCEPyE7aDwrtR8D",
   "5EhrCtDaQRYjVbLi7BafbGpFqcMhjZJdu8eW8gy6VRXh6HDp"
],

"palletGrandpa": {
        "authorities": [
          [
            "5CesK3uTmn4NGfD3oyGBd1jrp4EfRyYdtqL3ERe9SXv8jUHb",
            1
          ],
          [
            "5CRZoFgJs4zLzCCAGoCUUs2MRmuD5BKAh17pWtb62LMoCi9h",
            1
          ]
        ]
      },
```

准备好链规范文件customSpec.json后，将其转换为customSpecRaw.json。
./target/release/node-template build-spec --chain=customSpec.json --raw --disable-default-bootnode > customSpecRaw.json

这个customSpecRaw.json要保存起来，分享给别人。

# 跑起来两个节点
## 跑起来第一个节点
```
./target/release/node-template \
  --base-path /tmp/node01 \
  --chain ./customSpecRaw.json \
  --port 30333 \
  --ws-port 9944 \
  --rpc-port 9933 \
  --telemetry-url 'wss://telemetry.polkadot.io/submit/ 0' \
  --validator \
  --rpc-methods Unsafe \
  --name MyNode01 \
  --ws-external \
  --rpc-external \
  --rpc-cors all
```
`--chain ./customSpecRaw.json`指定了刚才生成的链规范。

```
Sep 24 13:28:56.804  INFO Substrate Node    
Sep 24 13:28:56.804  INFO ✌️  version 2.0.0-24da767-x86_64-linux-gnu    
Sep 24 13:28:56.804  INFO ❤️  by Substrate DevHub <https://github.com/substrate-developer-hub>, 2017-2020    
Sep 24 13:28:56.804  INFO 📋 Chain specification: Local Testnet    
Sep 24 13:28:56.804  INFO 🏷  Node name: MyNode01    
Sep 24 13:28:56.804  INFO 👤 Role: AUTHORITY    
Sep 24 13:28:56.804  INFO 💾 Database: RocksDb at /tmp/node01/chains/local_testnet/db    
Sep 24 13:28:56.804  INFO ⛓  Native runtime: node-template-1 (node-template-1.tx1.au1)    
Sep 24 13:28:57.188  INFO 🔨 Initializing Genesis block/state (state: 0xe3cb…c5ca, header-hash: 0x0ded…9b9d)    
Sep 24 13:28:57.191  INFO 👴 Loading GRANDPA authority set from genesis on what appears to be first startup.    
Sep 24 13:28:57.380  INFO ⏱  Loaded block-time = 6000 milliseconds from genesis on first-launch    
Sep 24 13:28:57.381  WARN Using default protocol ID "sup" because none is configured in the chain specs    
Sep 24 13:28:57.382  INFO 🏷  Local node identity is: 12D3KooWQa2M77x2hFviVAFLHt9pMUYQVC93fdiVMKDbL3XvYSzj (legacy representation: 12D3KooWQa2M77x2hFviVAFLHt9pMUYQVC93fdiVMKDbL3XvYSzj)    
Sep 24 13:28:57.402  INFO 📦 Highest known block at #0    
Sep 24 13:28:57.403  INFO 〽️ Prometheus server started at 127.0.0.1:9615    
Sep 24 13:28:57.434  INFO Listening for new connections on 127.0.0.1:9944.    
Sep 24 13:29:02.436  INFO 💤 Idle (0 peers), best: #0 (0x0ded…9b9d), finalized #0 (0x0ded…9b9d), ⬇ 0 ⬆ 0    
Sep 24 13:29:07.437  INFO 💤 Idle (0 peers), best: #0 (0x0ded…9b9d), finalized #0 (0x0ded…9b9d), ⬇ 0 ⬆ 0
```

看到这一行信息
```
Local node identity is: 12D3KooWQa2M77x2hFviVAFLHt9pMUYQVC93fdiVMKDbL3XvYSzj
```
这是PeerID，我们需要记录下来

## 跑起来第二个节点
```
./target/release/node-template \
  --base-path /tmp/node02 \
  --chain ./customSpecRaw.json \
  --port 30334 \
  --ws-port 9945 \
  --rpc-port 9934 \
  --telemetry-url 'wss://telemetry.polkadot.io/submit/ 0' \
  --validator \
  --rpc-methods Unsafe \
  --name MyNode02 \
  --bootnodes /ip4/127.0.0.1/tcp/30333/p2p/12D3KooWQa2M77x2hFviVAFLHt9pMUYQVC93fdiVMKDbL3XvYSzj \
  --ws-external \
  --rpc-external \
  --rpc-cors all
```

这里看到有一句
```
--bootnodes /ip4/127.0.0.1/tcp/30333/p2p/12D3KooWQa2M77x2hFviVAFLHt9pMUYQVC93fdiVMKDbL3XvYSzj
```
指定了IP，Port和PeerID

# 为两个节点设置key
到目前为止，网络不能出块，我们还需要为节点设置key。

新建文件夹keys

填写4个文件

1a.json
```
{
  "jsonrpc":"2.0",
  "id":1,
  "method":"author_insertKey",
  "params": [
    "aura",
    "infant salmon buzz patrol maple subject turtle cute legend song vital leisure",
    "0x0a11c9bcc81f8bd314e80bc51cbfacf30eaeb57e863196a79cccdc8bf4750d21"
  ]
}
```

1g.json
```
{
  "jsonrpc":"2.0",
  "id":1,
  "method":"author_insertKey",
  "params": [
    "gran",
    "infant salmon buzz patrol maple subject turtle cute legend song vital leisure",
    "0x1a0e2bf1e0195a1f5396c5fd209a620a48fe90f6f336d89c89405a0183a857a3"
  ]
}
```

2a.json
```
{
  "jsonrpc":"2.0",
  "id":1,
  "method":"author_insertKey",
  "params": [
    "aura",
    "paper next author index wedding frost voice mention fetch waste march tilt",
    "0x74cca68a32156615a5923c67024db70da5e7ed36e70c8cd5bcf3556df152bb6d"
  ]
}
```

2g.json
```
{
  "jsonrpc":"2.0",
  "id":1,
  "method":"author_insertKey",
  "params": [
    "gran",
    "paper next author index wedding frost voice mention fetch waste march tilt",
    "0x0fe9065f6450c5501df3efa6b13958949cb4b81a2147d68c14ad25366be1ccb4"
  ]
}
```

通过RPC分别向两个节点设置key
```
curl http://178.128.102.21:9933 -H "Content-Type:application/json;charset=utf-8" -d "@keys/1a.json"
curl http://178.128.102.21:9933 -H "Content-Type:application/json;charset=utf-8" -d "@keys/1g.json"
curl http://178.128.102.21:9934 -H "Content-Type:application/json;charset=utf-8" -d "@keys/2a.json"
curl http://178.128.102.21:9934 -H "Content-Type:application/json;charset=utf-8" -d "@keys/2g.json"
```

重启节点，从打印信息得知出块和确认块都正常了。
```
Sep 24 13:37:33.863  INFO Substrate Node    
Sep 24 13:37:33.864  INFO ✌️  version 2.0.0-24da767-x86_64-linux-gnu    
Sep 24 13:37:33.864  INFO ❤️  by Substrate DevHub <https://github.com/substrate-developer-hub>, 2017-2020    
Sep 24 13:37:33.864  INFO 📋 Chain specification: Local Testnet    
Sep 24 13:37:33.864  INFO 🏷  Node name: MyNode02    
Sep 24 13:37:33.864  INFO 👤 Role: AUTHORITY    
Sep 24 13:37:33.864  INFO 💾 Database: RocksDb at /tmp/node02/chains/local_testnet/db    
Sep 24 13:37:33.864  INFO ⛓  Native runtime: node-template-1 (node-template-1.tx1.au1)    
Sep 24 13:37:33.918  WARN Using default protocol ID "sup" because none is configured in the chain specs    
Sep 24 13:37:33.918  INFO 🏷  Local node identity is: 12D3KooWBHwymjRsTipVZbGqiZV2rtxJiwTjLzPKZ7rYMsa9poUn (legacy representation: 12D3KooWBHwymjRsTipVZbGqiZV2rtxJiwTjLzPKZ7rYMsa9poUn)    
Sep 24 13:37:33.942  INFO 📦 Highest known block at #23    
Sep 24 13:37:33.973  INFO Listening for new connections on 127.0.0.1:9945.    
Sep 24 13:37:34.486  INFO 🔍 Discovered new external address for our node: /ip4/127.0.0.1/tcp/30334/p2p/12D3KooWBHwymjRsTipVZbGqiZV2rtxJiwTjLzPKZ7rYMsa9poUn    
Sep 24 13:37:36.593  INFO ✨ Imported #24 (0xa7e8…7596)    
Sep 24 13:37:38.976  INFO 💤 Idle (1 peers), best: #24 (0xa7e8…7596), finalized #22 (0x753e…ddb0), ⬇ 1.5kiB/s ⬆ 1.5kiB/s
```