# 搭建nginx源站
[nginx源站支持http和https](https://github.com/yefy/any-proxy/wiki/nginx%E6%BA%90%E7%AB%99%E6%94%AF%E6%8C%81http%E5%92%8Chttps)  

# 编译运行anyproxy
cd $HOME  
git clone https://github.com/yefy/any-proxys.git  
cd any-proxys  
cargo build --release --bin anyproxy  
cp target/release/anyproxy ./any-proxy/anyproxy/examples/  
cd ./any-proxy/anyproxy/examples/  
./anyproxy  

(如果是使用CLion打开项目，Working directory 选择./any-proxy/anyproxy/examples/)    
# 测试
[port与domain模式配置](https://github.com/yefy/any-proxy/wiki/port%E4%B8%8Edomain%E6%A8%A1%E5%BC%8F%E9%85%8D%E7%BD%AE)  


# 检查配置
anyproxy -t
# 刷新配置
/bin/kill -s HUP $MAINPID 或 anyproxy -s reload
# 热加载配置，重新创建线程并优雅退出旧线程
/bin/kill -s USR1 $MAINPID 或 anyproxy -s reinit
# 正常停止
/bin/kill -s QUIT $MAINPID 或 ctrl_c(SIGINT) 或 anyproxy -s quit
# 快速停止
/bin/kill -s TERM $MAINPID 或 anyproxy -s stop
