# local-computer
连接本地的电脑

# 下载文件
wget https://mirror4.lzu.edu.cn/github-release/fatedier/frp/v0.72.0/frp_0.72.0_linux_amd64.tar.gz
tar -xzf frp_0.72.0_linux_amd64.tar.gz
cd frp_0.72.0_linux_amd64
sudo cp frpc /usr/local/bin/
sudo chmod +x /usr/local/bin/frpc
mkdir -p /etc/frp
nano /etc/frp/frpc.toml
