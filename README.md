#摸鱼大队私人仓库拉库介绍 -Github订阅青龙拉库说明

首先进入青龙容器终端docker exec -it qinglong bash
宝塔面板直接在容器选择终端

生成兼容 RSA 4096 密钥（青龙全版本兼容）命令
ssh-keygen -t rsa -b 4096 -C "qinglong-deploy" -f /root/ql_deploy -N ""

获取公钥cat /root/ql_deploy.pub
ssh开头的公钥发给群主

获取私钥cat /root/ql_deploy

把全部内容，包含 BEGIN/END 两行完整复制，不要前后空行、不要加空格。
面板设置
code脚本拉库地址git@github.com:FishingBrigade/code.git
核心群拉库地址git@github.com:FishingBrigade/token.git

私钥是我们获取的私钥全部内容

运行订阅


拉库成功

关注公众号：摸鱼大队





#摸鱼大队私人仓库拉库介绍 -Github订阅呆呆拉库说明

进入呆呆面板终端# 进入容器交互式终端 docker exec -it daidai-panel bash
宝塔面板可以直接访问终端

容器内生成 SSH 密钥对一路回车（不要设置密钥密码，否则拉库会卡住）
ssh-keygen -t rsa -C "431424070@qq.com"


获取完整公钥   cat ~/.ssh/id_rsa.pub     ssh公钥发给群主

私钥转换将现有私钥转换为 PEM 格式（推荐，无需重新生成公钥
ssh-keygen -p -m PEM -f ~/.ssh/id_rsa

获取私钥    cat ~/.ssh/id_rsa

呆呆面板订阅配置


新建密钥

设置订阅
code仓库地址git@github.com:FishingBrigade/code.git核心群仓库地址git@github.com:FishingBrigade/token.git

执行拉取

拉取成功

关注公众号： 摸鱼大队
