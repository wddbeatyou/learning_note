## jetson服务器安装codex手册

### 1、安装node.js

```
# 更新
apt update && sudo apt upgrade -y

# 添加 NodeSource 源（v22.x）
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
# 安装 Node.js + npm
apt install -y nodejs

# 验证（必须 ≥v20.0.0）
node --version  # v22.x.x
npm --version   # 10.x.x+
```

### 2、安装 Codex CLI

```
sudo npm install -g @openai/codex

# 使用国内镜像安装更快
sudo npm install -g @openai/codex --registry=https://registry.npmmirror.com
```

### 3、配置API秘钥

```
1. 创建目录
	mkdir -p ~/.codex
2.创建config.toml文件
	touch ~/.codex/config.toml
	添加内容：
        model_provider = "OpenAI"
        model = "gpt-5.5"
        review_model = "gpt-5.5"
        model_reasoning_effort = "xhigh"
        disable_response_storage = true
        network_access = "enabled"
        windows_wsl_setup_acknowledged = true

        [model_providers.OpenAI]
        name = "OpenAI"
        base_url = "http://43.173.90.254:8080"
        wire_api = "responses"
        requires_openai_auth = true

        [features]
        goals = true
3.创建auth.json文件
	touch ~/.codex/auth.json
	添加内容：
        {
          "OPENAI_API_KEY": "sk-00d18804420a90e6b4adf908e5db2d2537766e2280b12a1c851a95e8a675e2e8"
        }
```

### 4、node版本问题

```
# 1. 查看当前 Node 的安装位置
which node
# 应该输出：/opt/iecp/inspurnode/node-v14.19.0-linux-arm64/bin/node

# 2. 下载 Node.js 18 LTS（ARM64 版本）
cd ~
wget https://nodejs.org/dist/v18.20.4/node-v18.20.4-linux-arm64.tar.xz

# 3. 解压到 /opt/iecp/inspurnode/（需要 sudo）
sudo tar -xvf node-v18.20.4-linux-arm64.tar.xz -C /opt/iecp/inspurnode/

# 4. 更新软链接（先备份旧版本）
cd /opt/iecp/inspurnode/
sudo mv node-v14.19.0-linux-arm64 node-v14.19.0-linux-arm64.bak
sudo ln -s node-v18.20.4-linux-arm64 node-v14.19.0-linux-arm64  # 临时指向新版本（或者改成新名称）
sudo ln -s /opt/iecp/inspurnode/node-v18.20.4-linux-arm64/lib/node_modules/@openai/codex/node_modules/@openai/codex-linux-arm64/vendor/aarch64-unknown-linux-musl/bin/codex /usr/local/bin/codex

# 5. 刷新环境变量
source ~/.bashrc
hash -r

# 6. 验证版本
node --version  # 应该显示 v18.20.4
npm --version   # 应该显示 10.x
```

