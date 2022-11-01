# 快速上手

- 目前本项目只支持 MacOS，其他平台暂时还没适配
- 本项目默认你的拥有以下开发环境：clang5.0+(支持C++ 17)，cmake 3.0+, wget, git

### 1. 拉取仓库
先吧本仓库拉到本地

```shell
git clone https://github.com/winily/universal-webview.git
```

### 2. 安装依赖
安装依赖的脚本在 scripts/install_dependencies.sh 中，只要在代码根目录下执行，然后等待安装即可

```shell
sh ./scripts/install_dependencies.sh
```

等待一段时间，最终输出

```shell
------------------编译完成------------------
```

### 3. 运行
最后执行 scripts/test.sh 脚本就会启动一个示例程序
```shell
sh ./scripts/test.sh
```
在 resource 中的是我使用 react 写的一个 Hello World 示例,编译后的文件，

