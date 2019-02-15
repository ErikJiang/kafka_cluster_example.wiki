# 使用 Makefile 简化构建命令


项目工程的构建往往会涉及到一些繁琐且重复的命令操作，一条条命令手动的去执行是一件相当让人烦躁的事情;

如果有一种工具，能够帮助我们管理整合这些琐碎的操作，并以一种简洁便利的方式构建我们的工程服务，那我们一定要学会感恩 🙇 ， awesome！

嗯，没有悬念，这个工具就是 Make！

关于安装的话，

如果是 like Uinx 系统，找到对应的包管理器，比如:`brew`、`apt`、`yum`，直接命令安装即可；

如果是 Windows 系统，劳驾下载 [mingw](http://www.mingw.org/category/wiki/download)，然后指定该 bin 目录设置环境变量；

使用 make，就需要通过编写 makefile 文件来构建规则；

Makefile 文件由一系列规则（rules）构成。每条规则的格式类似如下：
```
<target> : <prerequisites> 
[tab]  <commands>
```

### 目标 target

一个目标 <target> 对应一条规则，目标通常为文件名，但也可以表示某个操作名称；

但是如果表示为操作名称时，我们会称该目标为“伪目标（phony target）”；

如果定义的规则目标是一个伪目标，需要使用 `.PHONY: <target>` 进行声明，否则 make 会误认为该目标是一个文件；



make!

---


http://www.ruanyifeng.com/blog/2015/02/make.html

https://segmentfault.com/a/1190000016154678

https://github.com/krom/docker-compose-makefile

https://azer.bike/journal/a-good-makefile-for-go/

https://danyspin97.org/blog/makefiles-best-practices/

