# 前置条件
完成环境配置

https://github.com/Forgelabs/substrate-node-template/wiki/%E9%85%8D%E7%BD%AESubstrate%E6%89%80%E9%9C%80%E7%9A%84Rust%E7%8E%AF%E5%A2%83

# 编译
```
cargo build --release
```
build会产生target目录
最终生成的可执行文件是target/release/node-template

运行
通过下面的命令，我们可以以dev模式跑起一个节点（因为是dev模式，所以一个节点可以自己出块，生产模式下需要两个节点以上才能出块）。
```
./target/release/node-template --dev
```
控制台打印信息：

```
root@substrate-node:~/substrate-node-template# ./target/release/node-template --dev
Feb 22 03:38:18.125  WARN Running in --dev mode, RPC CORS has been disabled.
Feb 22 03:38:18.126  INFO Substrate Node
Feb 22 03:38:18.126  INFO ✌️  version 2.0.1-571448f-x86_64-linux-gnu
Feb 22 03:38:18.126  INFO ❤️  by Substrate DevHub <https://github.com/substrate-developer-hub>, 2017-2021
Feb 22 03:38:18.126  INFO 📋 Chain specification: Development
Feb 22 03:38:18.126  INFO 🏷  Node name: selfish-toothbrush-0008
Feb 22 03:38:18.126  INFO 👤 Role: AUTHORITY
Feb 22 03:38:18.126  INFO 💾 Database: RocksDb at /root/.local/share/node-template/chains/dev/db
Feb 22 03:38:18.126  INFO ⛓  Native runtime: node-template-100 (node-template-1.tx1.au1)
Feb 22 03:38:18.207  WARN Using default protocol ID "sup" because none is configured in the chain specs
Feb 22 03:38:18.208  INFO 🏷  Local node identity is: 12D3KooWDbLW2vUQvc5WyNVz39pa4TzoS2rEKgzPY5P5y4NKocS3 (legacy representation: 12D3KooWDbLW2vUQvc5WyNVz39pa4TzoS2rEKgzPY5P5y4NKocS3)
Feb 22 03:38:18.248  INFO 📦 Highest known block at #1
Feb 22 03:38:18.249  INFO 〽️ Prometheus server started at 127.0.0.1:9615
```

上面的打印信息里有一行
```
Database: RocksDb at /root/.local/share/node-template/chains/dev/db
```
数据存储目录是在/root/.local/share/node-template，如果需要清空数据，则把这个目录删除即可。

