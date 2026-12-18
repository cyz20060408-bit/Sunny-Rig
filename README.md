![Sunny 挥手打招呼。Blender 4.5 角色模型，含 47 根骨骼、表情控制和 7 秒动作演示](Sunny-Cover.png)

**[下载 Sunny_Rig.blend（4.3 MiB）](https://github.com/cyz20060408-bit/Sunny-Rig/raw/refs/heads/main/Sunny_Rig.blend)**　·　[查看模型文件](Sunny_Rig.blend)　·　[查看三视图](Sunny-Turnaround.png)

Sunny 是一个绿眼睛、圆肚皮的黄色小家伙。用 Blender 4.5 打开文件，就能让它挥手、眨眼，或者摆出自己的动作。模型、材质和骨骼控制器都在文件里，无需额外插件。

## 看动作演示

在 Blender 右上角的场景列表中选择 `02  Sunny  |  Demo`，将鼠标移到时间轴上，按空格播放。整段动画共 168 帧，以每秒 24 帧循环播放。

![第 40 帧挥手、第 94 帧下蹲眨眼、第 137 帧抬膝](Sunny-Poses.png)

## 给 Sunny 摆姿势

切换到 `01  Sunny  |  Rig`，在姿态模式下选中控制器。这个场景与演示动画相互独立。

| 想做的动作 | 操作 |
| --- | --- |
| 转身 | 选中脚下的 `root` 大圈，依次按 `R`、`Z` |
| 蹲下 | 选中髋部的 `pelvis`，依次按 `G`、`Z`，向下移动 |
| 抬脚 | 选中 `foot_ik.L` 或 `foot_ik.R`，按 `G` 移动脚掌 |
| 改变视线 | 选中双眼之间的 `gaze`，按 `G` 移动，按 `Alt + G` 回正 |
| 眨眼或微笑 | 选中 `head`，在骨骼的自定义属性中调节 `Blink.L`、`Blink.R` 和 `Smile` |

完整控制说明可在 Blender 文本编辑器的 `Sunny  |  操作说明` 中查看。

## 角色三视图

![Sunny 的正面、侧面与背面](Sunny-Turnaround.png)
