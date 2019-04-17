**首先安装 upimg**

 - PS: 没有 node/yarn 环境先用 `brew install node yarn` 安装
 - PS: 没有 brew 环境先去 https://brew.sh/ 安装

```
yarn global add @upimg/cli
```

**找到 Automator（自动操作）**

![](https://img10.360buyimg.com/img/jfs/t1/30486/13/12144/769437/5cb6a1a1E73ae4bde/2b239cc745f488e2.png)

**选择快速操作**

![](https://img10.360buyimg.com/img/jfs/t1/36853/39/2640/466839/5cb6a178E19a868b8/94a03ce555b23701.png)

**如下图设置相关信息**

```
PATH=/usr/local/bin:$PATH
upimg --raw "$@" | pbcopy
```

![](https://img10.360buyimg.com/img/jfs/t1/37196/16/2670/187959/5cb6a0faE15c8d802/4356d91e3b11caaf.png)

保存后可以在图片文件右键菜单中看到选项，点击上传到图床，在顶部状态栏会出现一个转动的小齿轮，图片上传完成后右上角会弹出通知，同时剪贴板会存放有已经上传图片的图床地址，直接 command+v 粘贴即可。

![](https://img10.360buyimg.com/img/jfs/t1/33014/1/4082/560373/5cb6a095Eed2f06f2/3bc381f08af4e603.png)