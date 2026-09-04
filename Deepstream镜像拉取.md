## Deepstream镜像拉取

### 一、操作流程

```
1.进入网址：https://catalog.ngc.nvidia.com/

2.NGC登录：
	账号：wdd930817
	密码：wdd@930817

3.点击账号头像，选择"Account Settings",滑到页面底部，点击"Generate API Key"进入，然后点击“Generate Personal Key”生成秘钥。
    NGC API Key秘钥：
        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

4.本地服务器登录NGC：
	输入指令：
        docker login nvcr.io
        Username: $oauthtoken
        Password: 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
	
	出现以下信息，代表登录成功：
	   Username: $oauthtoken
        Password: 

        WARNING! Your credentials are stored unencrypted in '/home/supcon/.docker/config.json'.
        Configure a credential helper to remove this warning. See
        https://docs.docker.com/go/credential-store/

        Login Succeeded
5.拉取镜像：
	docker pull nvcr.io/nvidia/deepstream:7.0-triton-multiarch
```