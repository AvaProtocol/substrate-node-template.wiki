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
  --bootnodes /ip4/178.128.102.21/tcp/30333/p2p/12D3KooWN8EfMPiEyNhyHHkAAqepWyDX4RvsGNBGnGf199GyayWn \
  --ws-external \
  --rpc-external \
  --rpc-cors all
```