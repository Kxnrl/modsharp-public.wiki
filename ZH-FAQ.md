# Q: 我可以用Metamod吗？
不能。

# Q: 我可以用{这里插入任意需要Metamod的插件}
不能，你都没Metamod你咋用这些？

# Q: Metamod能不能和ModSharp一起用？
不能，你这么用的话会当场崩溃。

# Q: 是否提供CS2Fixes那些基本的Fix？
是。

# Q: 我如何添加Workshop Addon?
启动项添加`-dual_addon {这里填入你的workshop addon id}`。
> [!NOTE]
> 请注意，我们只允许设置一个Addon，请优化你的资源文件。

# Q: 为什么不考虑兼容Metamod？
1. 兼容Metamod=兼容hl2sdk+sourcehook+历史遗留问题。
2. 当年开始做的时候metamod甚至还没有完成对起源2的适配。
3. hl2sdk会极大的污染我们的项目，以及其过于重量级，所以我们干脆直接重新实现了。

在我看来，Metamod已经完成了历史使命，我们该翻开新的一页了。

# Q: 在哪下载？
看[Action](https://github.com/Kxnrl/modsharp-public/actions)一栏

# Q: 怎么写插件？
https://github.com/Kxnrl/ModSharp-Module-Example

# Q: 怎么装插件？
以上述项目为例，打包至`{CS2目录}/game/sharp/modules/Sparkle`文件夹中

> [!NOTE]
> 你dll所在的地方会类似于`{CS2目录}/game/sharp/modules/Sparkle/Sparkle.dll`

# Q: 我可以在不装插件的情况下启动吗？
不能，你会当场炸。

> [!NOTE]
> 有些人反馈没有`modules`文件夹，新建一个不就好了。

