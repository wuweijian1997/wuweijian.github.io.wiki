> 环境：centOS,某芸
## 1.安装pip

> 由于安装的是python 版本的 shadowsocks，所以首先安装pip
```
$ curl "https://bootstrap.pypa.io/get-pip.py" -o "get-pip.py"

$ python get-pip.py
```
## 2.安装shadowsocks
```
$ pip install --upgrade pip
$ pip install shadowsocks
```
## 3.创建配置文件
```
$ sudo mkdir /etc/shadowsocks

$ sudo vi /etc/shadowsocks/shadowsocks.json
```
配置文件内容：把自己需要的修改以下就可以了，基本就是端口密码什么的
```
{
"server":"::",
"mode":"tcp_only",
"server_port":1997,
"local_port":1080,
"password":"xxxxxxxxxxxxxxxxxxxx",
"timeout":300,
"method":"aes-256-cfb",
"plugin":"obfs-server",
"plugin_opts":"obfs=http;failover=www.baidu.com:80"
}
```
## 启动
```
$ sudo ssserver -c /etc/shadowsocks/shadowsocks.json -d start
```
## 停止
```
$ ssserver -c /etc/shadowsocks/shadowsocks.json -d stop
```
参考链接：https://www.jianshu.com/p/e990897aeaec
VPS+shadowsocks-libev搭建科学上网方式 https://www.dazhuanlan.com/2019/10/18/5da9862aa5782/
