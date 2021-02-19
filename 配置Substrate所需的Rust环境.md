# STEP1: 安装依赖
```
sudo apt update
# May prompt for location information
sudo apt install -y cmake pkg-config libssl-dev git build-essential clang libclang-dev curl libz-dev
```

# STEP2: 安装Rust
```
# Install
curl https://sh.rustup.rs -sSf | sh
# Configure
source ~/.cargo/env
# 使用特定版本的Rust
rustup default nightly-2020-10-05
# 配置Wasm工具链
rustup target add wasm32-unknown-unknown --toolchain nightly-2020-10-05
```

# 参考
https://substrate.dev/docs/en/knowledgebase/getting-started/