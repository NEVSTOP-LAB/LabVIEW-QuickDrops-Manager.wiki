```
Default Shortcut - [G]
Default Shortcut - [Shift][G]
```

-----

**link**: [Create a Place VI Contents](https://decibel.ni.com/content/docs/DOC-12725)
**Author**:Jarrod S


(Note: The following shortcut was originally posted by Jarrod S. on the NI Forums here.  I decided to give his shortcut a more permanent home in the Quick Drop Enthusiasts group.)

This Quick Drop Keyboard Shortcut allows you to create a Place VI Contents VI (formerly called a "Merge VI") of your diagram selection and automatically create a user.lib palette entry for it, so that you can easily drop that selection of code in the future.  Follow these steps to use this shortcut:

Save the attached VI in your <LabVIEW>\resource\dialog\QuickDrop\plugins folder.  No LabVIEW restart is required.
Select something on your diagram that you wish to make into a Place VI Contents VI.
Press Ctrl-Space-Ctrl-Shift-G.
Specify a name for this Place VI Contents VI.
Create an icon

Now you have a Place VI Contents VI that contains this diagram selection that you can use from your palettes (or Quick Drop).  Note that in step (3) above, if you had pressed Ctrl-Space-Ctrl-G instead, the palettes would not be refreshed automatically, and you would have to restart LabVIEW in order to use the new Place VI Contents VI.

Note:  All Place VI Contents VIs that are created with this shortcut are stored in <LabVIEW Data>\QuickDrop Templates.  The actual .mnu files that provide the palette entries are stored in <LabVIEW>\user.lib\QuickDrop Templates Palette.mnu.

-----

**link**：[Create a Place VI Contents](https://decibel.ni.com/content/docs/DOC-12725)
**Author**：Jarrod S

（说明：以下快捷键最初由 Jarrod S. 发布在 NI 论坛，这里为它提供了一个更稳定的存放位置。）

该 Quick Drop 快捷键可以把你框图上的选区做成一个 Place VI Contents VI（早期称为“Merge VI”），并自动创建 user.lib 选板项，这样以后就能很方便地复用这段代码。使用步骤：

把本 VI 保存到 `<LabVIEW>\resource\dialog\QuickDrop\plugins` 目录，不需要重启 LabVIEW。
在框图上选中要制作成 Place VI Contents VI 的内容。
按 Ctrl-Space-Ctrl-Shift-G。
为该 Place VI Contents VI 指定名称。
创建图标。

现在你就得到了一个包含选区代码的 Place VI Contents VI，可以从选板（或 Quick Drop）中使用它。注意：如果第 3 步按的是 Ctrl-Space-Ctrl-G，则选板不会自动刷新，需要重启 LabVIEW 才能使用新建的 Place VI Contents VI。

注意：用该快捷键创建的所有 Place VI Contents VI 都存放在 `<LabVIEW Data>\QuickDrop Templates`；提供选板项的 .mnu 文件存放在 `<LabVIEW>\user.lib\QuickDrop Templates Palette.mnu`。
