# Q: Can I use Metamod?
No.

# Q: Can I use {Insert any plugins where requires Metamod}?
No. How can you use them without Metamod?

# Q: What will happen if I both use Metamod and ModSharp?
You will get crash.

# Q: Things about CS2 Fixes provided?
Yes.

# Q: How Can I Add Workshop Addon?
Command line add arg `-dual_addon {Insert your own addon id}`。
> [!NOTE]
> We only allow you to set 1 single addon ID. Optimize your custom resources.

# Q: Why not consider compatibility with Metamod?
1. Compatibility with Metamod = compatibility with hl2sdk + sourcehook + legacy issues.
2. When we started the project back then, Metamod hadn't even completed its adaptation for Source 2.
3. hl2sdk would heavily contaminate our project, and it is also overly cumbersome—so we simply chose to re-implement the relevant functions ourselves.

In my view, Metamod has fulfilled its historical mission, and it's time for us to turn a new page.

# Q: How can I download?
Check [action](https://github.com/Kxnrl/modsharp-public/actions) tab.

# Q: How to write modules?
https://github.com/Kxnrl/ModSharp-Module-Example

# Q: How to install modules?
With the example project what I stated above，publish to `{CS2 Directory}/game/sharp/modules/Sparkle` directory.

> [!NOTE]
> Your dll location will be placed into `{CS2 Directory}/game/sharp/modules/Sparkle/Sparkle.dll`

# Q: Can I startup without any module?
No, you will crash.

> [!NOTE]
> If you don't have `modules` directory, just create one.
