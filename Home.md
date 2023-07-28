# 结界简明开发指南

## 这是什么

通过阅读这个Wiki，你会得知如何创建在自己的mod里通过使用Kekkai（结界）/DanmakuCore（弹幕核心）创建弹幕、符卡。

## 为什么需要Kekkai

结界是一个基于弹幕核心的lib-mod，旨在为Java开发者提供更加便利的API，但是许多有用的API仍然存在于弹幕核心中，结界没有必要再去实现一遍，记住，结界的目的不是再创建一个弹幕核心，而是延续弹幕核心的开发。

## 为什么Kekkai需要集成DanmakuCore和Mirror

1.12的版本下，DanmakuCore和Mirror在目前来看已经停止了大部分的开发活动，虽然Katrix仍在致力于编写1.19+的弹幕核心，但这并不代表TeamNigthclipse的Maven仍然可用，因此引入DanmakuCore和Mirror只有本地引入二进制文件这种方法，而结界则是集成了DanmakuCore和Mirror，引入结界的同时可以引入DanmakuCore和Mirror。

## 为什么需要Wiki

DanmakuCore和Mirror没有文档，于是我找上Katrix来帮助我进行结界的开发指导，我再通过对DanmakuCore和Mirror痛苦地解读后才有了结界

尽管已经简化了许多步骤，但使用一个新的lib，对于许多开发者来说难以下手，因此经过考虑后，写了这篇wiki，希望能够为你提供帮助，但既然命名为简明开发指南，结界的更多功能我希望你自己去探索。

## 寻求帮助 & 提供建议

欢迎加入QQ群752204159谢谢喵~
