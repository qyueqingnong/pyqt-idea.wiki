系统为windows11，具体步骤如下：

第一种方式：

1. 下载Poedit安装包安装 地址为：https://poedit.net/
2. 我默认安装在了C:\Program Files (x86)\Poedit,当前目录继续进入\GettextTools\bin下
3. cmd命令提示符(假设po文件在D:\test.po)，输入，msgunfmt.exe D:\test.po -o D:\[test.mo](http://test.mo/) 如果报错，则使用msgfmt.exe D:\test.po -o D:\[test.mo](http://test.mo/)


第二种方式：

1. 安装好Poedit后，打开该软件界面
2. 选择浏览文件，打开po文件
3. 点击左上角保存即可自动在po的当前目录自动生成mo文件