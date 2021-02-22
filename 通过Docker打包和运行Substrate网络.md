# STEP1: 克隆代码
```
git clone -b v2.0.1 --depth 1 https://github.com/substrate-developer-hub/substrate-node-template
```

# STEP2: 生成节点key
参与区块链的节点需要自己的key，我们接下来要跑两个节点，需要生成两个key。

先将subkey这个工具安装到系统里。
```
cargo install --force subkey --git https://github.com/paritytech/substrate --version 2.0.0 --locked
```
为第一个节点生成生成sr25519和ed25519的key
```
subkey generate --scheme sr25519
Secret phrase `asset reveal couple apple voyage bench useless accuse gesture guilt skirt whisper` is account:
  Secret seed:      0xa2b0200f9666b743402289ca4f7e79c9a4a52ce129365578521b0b75396bd242
  Public key (hex): 0x0a11c9bcc81f8bd314e80bc51cbfacf30eaeb57e863196a79cccdc8bf4750d21
  Account ID:       0x0a11c9bcc81f8bd314e80bc51cbfacf30eaeb57e863196a79cccdc8bf4750d21
  SS58 Address:     5CHucvTwrPg8L2tjneVoemApqXcUaEdUDsCEPyE7aDwrtR8D

subkey inspect --scheme ed25519 "infant salmon buzz patrol maple subject turtle cute legend song vital leisure"
Secret phrase `asset reveal couple apple voyage bench useless accuse gesture guilt skirt whisper` is account:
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

# STEP3: 创建自定义链规范
首先，我们需要将本地的链规范导出到名为customSpec.json的文件中。
```
# Export the local chainspec to json
./target/release/node-template build-spec --disable-default-bootnode --chain local > customSpec.json
2020-05-28 13:29:05 Building chain spec
```
文件内容如下:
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
```
./target/release/node-template build-spec --chain=customSpec.json --raw --disable-default-bootnode > customSpecRaw.json
```
这个customSpecRaw.json要保存起来，分享给别人。

# STEP4: 编写Dockerfile，打包镜像

Dockerfile
```
# 基础镜像
FROM rust

# 维护者信息
MAINTAINER imstar15@qq.com

# 复制文件
COPY . /root/substrate-node-template/

# 工作目录
WORKDIR /root/substrate-node-template

# 安装依赖，配置rust版本和组件
RUN apt-get update && apt-get install -y cmake pkg-config libssl-dev git build-essential clang libclang-dev curl libz-dev && rustup default nightly-2020-10-05 && rustup target add wasm32-unknown-unknown --toolchain nightly-2020-10-05

# 编译
RUN cargo build --release
```

打包镜像
```
docker build -t open-grant .
```
这里会自动地下载依赖、编译substrate和打包，打包成功之后输入命令查看镜像文件。
```
docker images

REPOSITORY            TAG                 IMAGE ID       CREATED         SIZE
open-grant            latest              96d5a1b6b40f   13 hours ago    5.9GB
```

# 通过docker-compose启动节点

## 启动第一个节点

编辑第一个节点的docker-compose文件

docker-compose.yml
```
services:
  node01:
    container_name: open-grant-node01
    image: open-grant
    working_dir: /root/substrate-node-template
    ports:
      - "9944:9944"
      - "9933:9933"
      - "30333:30333"
    environment:
      - CARGO_HOME=/root/substrate-node-template/.cargo
    volumes:
      - .:/root/substrate-node-template
      - type: bind
        source: ./.local
        target: /root/.local
    command: bash -c "./target/release/node-template --base-path /tmp/node01 --chain ./customSpecRaw.json --port 30333 --ws-port 9944 --rpc-port 9933 --telemetry-url 'wss://telemetry.polkadot.io/submit/ 0' --validator --rpc-methods Unsafe --name MyNode01 --ws-external --rpc-external --rpc-cors all"
```

启动第一个节点
```
docker-compose up node01
```
打印出下面的信息
```
root@substrate-node:~/substrate-node-template# docker-compose up node01
Building with native build. Learn about native build in Compose here: https://docs.docker.com/go/compose-native-build/
Starting open-grant-node01 ... done
Attaching to open-grant-node01
open-grant-node01 | Feb 22 09:00:22.883  WARN It isn't safe to expose RPC publicly without a proxy server that filters available set of RPC methods.
open-grant-node01 | Feb 22 09:00:22.884  WARN It isn't safe to expose RPC publicly without a proxy server that filters available set of RPC methods.
open-grant-node01 | Feb 22 09:00:22.884  INFO Substrate Node
open-grant-node01 | Feb 22 09:00:22.884  INFO ✌️  version 2.0.1-571448f-x86_64-linux-gnu
open-grant-node01 | Feb 22 09:00:22.885  INFO ❤️  by Substrate DevHub <https://github.com/substrate-developer-hub>, 2017-2021
open-grant-node01 | Feb 22 09:00:22.885  INFO 📋 Chain specification: Local Testnet
open-grant-node01 | Feb 22 09:00:22.885  INFO 🏷  Node name: MyNode01
open-grant-node01 | Feb 22 09:00:22.885  INFO 👤 Role: AUTHORITY
open-grant-node01 | Feb 22 09:00:22.885  INFO 💾 Database: RocksDb at /tmp/node01/chains/local_testnet/db
open-grant-node01 | Feb 22 09:00:22.886  INFO ⛓  Native runtime: node-template-100 (node-template-1.tx1.au1)
open-grant-node01 | Feb 22 09:00:22.921  WARN Using default protocol ID "sup" because none is configured in the chain specs
open-grant-node01 | Feb 22 09:00:22.922  INFO 🏷  Local node identity is: 12D3KooWSu4tGiq4h3dLvNJR18Scnxb1ofHZWnwaoEyRjLYZgp1a (legacy representation: 12D3KooWSu4tGiq4h3dLvNJR18Scnxb1ofHZWnwaoEyRjLYZgp1a)
```
这里看到有一句
```
--bootnodes /ip4/127.0.0.1/tcp/30333/p2p/12D3KooWQa2M77x2hFviVAFLHt9pMUYQVC93fdiVMKDbL3XvYSzj
```
指定了IP，Port和PeerID

## 启动第二个节点

在docker-compose文件里编写第二个节点信息：

docker-compose.yml
```
services:
  node01:
  //-- snip --
  node02:
    container_name: open-grant-node02
    image: open-grant
    working_dir: /root/substrate-node-template
    ports:
      - "7744:9944"
      - "7733:9933"
      - "30111:30333"
    environment:
      - CARGO_HOME=/root/substrate-node-template/.cargo
    volumes:
      - .:/root/substrate-node-template
      - type: bind
        source: ./.local
        target: /root/.local
    command: bash -c "./target/release/node-template --base-path /tmp/node02 --chain ./customSpecRaw.json --port 30333 --ws-port 9944 --rpc-port 9933 --telemetry-url 'wss://telemetry.polkadot.io/submit/ 0' --validator --rpc-methods Unsafe --name MyNode02 --bootnodes /ip4/127.0.0.1/tcp/30333/p2p/12D3KooWSu4tGiq4h3dLvNJR18Scnxb1ofHZWnwaoEyRjLYZgp1a --ws-external --rpc-external --rpc-cors all"
```
通过--bootnodes参数指定ip, port和PeerID。

启动节点
```
docker-compose up node02
```

# 设置节点的密钥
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
curl http://127.0.0.1:9933 -H "Content-Type:application/json;charset=utf-8" -d "@keys/1a.json"
curl http://127.0.0.1:9933 -H "Content-Type:application/json;charset=utf-8" -d "@keys/1g.json"
curl http://127.0.0.1:9934 -H "Content-Type:application/json;charset=utf-8" -d "@keys/2a.json"
curl http://127.0.0.1:9934 -H "Content-Type:application/json;charset=utf-8" -d "@keys/2g.json"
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

# 让docker container后台运行
## 以后台运行的方式启动node01和node02
```
docker-compose up -d node01
docker-compose up -d node02
```
## 查看containers
```
docker ps -a

CONTAINER ID   IMAGE         COMMAND                  CREATED        STATUS                    PORTS                                                                      NAMES
16277fbe5ff4   open-grant    "bash -c './target/r…"   6 hours ago    Up 6 seconds              0.0.0.0:7733->9933/tcp, 0.0.0.0:7744->9944/tcp, 0.0.0.0:30111->30333/tcp   open-grant-node02
776d81f191c3   open-grant    "bash -c './target/r…"   6 hours ago    Up 9 seconds              0.0.0.0:9933->9933/tcp, 0.0.0.0:9944->9944/tcp, 0.0.0.0:30333->30333/tcp   open-grant-node01
```

## 查看container的打印信息
```
docker logs --tail=10 -f  776d81f191c3
```
