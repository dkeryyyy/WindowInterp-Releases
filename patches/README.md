# FrameGlide v2.0 窗口插帧补丁

这两份补丁基于 [v2.0 发布页的 FrameGlide-Source-2.0.zip](https://github.com/lrylnx/WindowInterp-Releases/releases/download/v2.0/FrameGlide-Source-2.0.zip)。发布仓库只保存补丁。要在后续版本中使用这些改动，需要在源码仓库中移植并重新构建。

| 顺序 | 文件 | 内容 |
| --- | --- | --- |
| 1 | [0001-window-overlay.patch](0001-window-overlay.patch) | 调度中心、窗口遮挡与拖动、画面恢复、透明圆角及对应测试 |
| 2 | [0002-hide-control-bar.patch](0002-hide-control-bar.patch) | 隐藏底部控制条的中英文设置、运行中切换和偏好保存，以及设置与菜单测试 |

## 应用与验证

将源码压缩包保存到「下载」目录。以下命令从本发布仓库根目录执行，在临时目录内解压和构建，不会替换已安装的应用。第二份补丁依赖第一份对控制条显示条件的修改。

```zsh
(
  set -e
  patches="$PWD/patches"
  archive="$HOME/Downloads/FrameGlide-Source-2.0.zip"
  echo "ad1993fe39c08e1838a68665763f9f1f830243b96a8ce322522e233acd016397  $archive" | shasum -a 256 -c -
  src=$(mktemp -d)
  ditto -x -k "$archive" "$src"
  cd "$src"
  for patch in 0001-window-overlay.patch 0002-hide-control-bar.patch; do
    git apply --check "$patches/$patch"
    git apply "$patches/$patch"
  done
  zsh build.sh
  zsh dev/verify.sh
  zsh dev/check-workspace.sh
)
```

## 实机复核

- 在视频或手动模式下开启窗口插帧。三指上滑进入调度中心，中途停住、反向滑回，再完整进出一次。缩略图阶段应让出原窗口，回到桌面后画面应在原位置恢复。
- 拖动窗口并连续调整尺寸，再用同一应用和其他应用的窗口分别遮挡它。检查前台窗口能正常操作，原窗口没有残留的画面或黑色尖角。最小化再恢复后检查是否出现旧帧或黑屏。
- 在「设置 → 通用 → 画面悬浮信息」勾选「隐藏底部插帧控制条」。移动鼠标时底条应保持隐藏，原按钮区域应能直接操作下方应用。用菜单栏暂停、继续和停止插帧，重启后检查偏好仍然生效。
- 取消勾选后，移动鼠标应唤出控制条，静止约 3 秒后自动隐藏。右上角统计面板保持独立，浮条详情偏好保留。

调度中心的提前检测参考了 macOS 26 的 Dock 窗口层级，系统版本变化可能影响时机。跨显示器、跨空间和不同速度的触控板手势仍需在目标版本上复核。
