```
Default Shortcut - [S]
```

-----

**link**: [QDKS - State Machine from Enum](https://forums.ni.com/t5/Quick-Drop-Enthusiasts/QDKS-State-Machine-from-Enum/gpm-p/3524404?profile.language=zh-CN)
**Author**:Eric M.

I am kind of emo to post my first QD here. I figured this one would be of use for quite a bunch of developers.

Goal :
Pretty much everyone uses state machines as this is a rather basic but efficient design pattern that can be mixed together with others DPs. Whichever the platform (RT, FPGA, Win), an application will most likely include a state machine (or more!).

First thing : create the enum that will describe the states of the machine. Yeah well, with this QDKS, that's roughly the only thing you will need to do.

How-To :
- Copy the attached QD VI to the usual directory.
- Configure its key (S is fine !)
- Select an enum terminal or constant in your BD. Make sure there is some free space at the right of the enum.
- Ctrl+Space Ctrl+Key. You've earned a state machine corresponding to the enum items.

-----

**link**：[QDKS - State Machine from Enum](https://forums.ni.com/t5/Quick-Drop-Enthusiasts/QDKS-State-Machine-from-Enum/gpm-p/3524404?profile.language=zh-CN)
**Author**：Eric M.

这是我第一次发布 QD，有点激动。我觉得它会对接下来的很多开发者有用。

目标：
几乎人人都在用状态机——这是相当基础但高效的设计模式，可以和其他模式混用。无论平台是 RT、FPGA 还是 Windows，一个应用很可能会包含一个（或多个）状态机！

第一步：先创建描述状态机各状态的枚举。有了这个 QDKS，基本上你只需要做这一步。

用法：
- 把 QD VI 复制到常用目录。
- 为它配置按键（S 就不错！）
- 在框图上选中一个枚举端子或常量，并确保枚举右侧有足够空间。
- Ctrl+Space Ctrl+Key。这样就得到了与枚举项对应的状态机。