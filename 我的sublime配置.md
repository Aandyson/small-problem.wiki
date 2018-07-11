# 第一次使用时需要安装包
`import urllib.request,os; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); open(os.path.join(ipp, pf), 'wb').write(urllib.request.urlopen( 'http://sublime.wbond.net/' + pf.replace(' ','%20')).read())`


# 主题
## Boxy Theme
[具体配置](https://github.com/ihodev/sublime-boxy)

## SyncedSidebarBg
边框颜色与主题颜色一致



# PEP8 Autoformat
自动utf-8排序
shift+ctrl+r

# Anaconda
好像是代码补全用的

# ConvertToUTF8
支持GBK

# SublimeLinter
错误语法

#Sublime CodeIntel 

代码自动提示

# IMESupport

功能：sublime中文输入法

简介：还在纠结 Sublime Text 中文输入法不能跟随光标吗？试试「IMESupport 」这个插件吧！目前只支持 Windows，在搜索等界面不能很好的跟随光标。

使用：Ctrl + Shift + P →输入pci →输入IMESupport →回车


# Trailing spaces

功能：检测并一键去除代码中多余的空格

简介：还在纠结代码中有多余的空格而显得代码不规范？或是有处女座情节？次插件帮你实现发现多余空格、一键删除空格、保存时自动删除多余空格，让你的代码规范清爽起来

使用：安装插件并重启，即可自动提示多余空格。一键删除多余空格：CTRL+SHITF+T（需配置），更多配置请点击标题。快捷键配置：在Preferences / Key Bindings – User加上代码（数组内）

`{ "keys": ["ctrl+shift+t"], "command": "delete_trailing_spaces" }`

# Git​Gutter
简介：指示代码中插入、修改、删除的地方


# SidebarEnhancements
左边框栏加强









