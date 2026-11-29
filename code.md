zisezicai上传的视频中的那串神秘代码不太清晰，下面是我个人验证后好用的版本

## C\# Console
```C#
UnityEngine.Screen.fullScreenMode = UnityEngine.FullScreenMode.Windowed;
UnityEngine.Screen.fullScreen = false;
UnityEngine.Screen.SetResolution(1280, 720, UnityEngine.FullScreenMode.Windowed);
```

## PS1
脚本1（请都在C:\xxx\hetaoprogram内运行）  

扩展名：.ps1  ~~应该都看的出来吧~~

```ps1
Add-Type -TypeDefinition @"
using System;
using System.Runtime.InteropServices;
public static class WinTop {
    [DllImport("user32.dll")]
    public static extern bool SetWindowPos(IntPtr h, IntPtr after, int x, int y, int cx, int cy, uint flags);
}
"@
$h = (Get-Process CodingLearning).MainWindowHandle
[WinTop]::SetWindowPos($h, [IntPtr](-2), 0, 0, 0, 0, 0x0003)
```

脚本2
```ps1
Add-Type -TypeDefinition @"
using System;
using System.Runtime.InteropServices;
public static class WinResize {
    [DllImport("user32.dll")] public static extern int GetWindowLong(IntPtr h, int index);
    [DllImport("user32.dll")] public static extern int SetWindowLong(IntPtr h, int index, int value);
    [DllImport("user32.dll")] public static extern bool SetWindowPos(IntPtr h, IntPtr after, int x, int y, int cx, int cy, uint flags);
}
"@
$h = (Get-Process CodingLearning).MainWindowHandle
$GWL_STYLE = -16
$style = [WinResize]::GetWindowLong($h, $GWL_STYLE)
# WS_THICKFRAME(0x40000) + WS_MAXIMIZEBOX(0x10000) + WS_MINIMIZEBOX(0x20000)
[WinResize]::SetWindowLong($h, $GWL_STYLE, ($style -bor 0x40000 -bor 0x10000 -bor 0x20000))
# SWP_FRAMECHANGED|SWP_NOMOVE|SWP_NOSIZE|SWP_NOZORDER = 0x27
[WinResize]::SetWindowPos($h, [IntPtr]::Zero, 0, 0, 0, 0, 0x27)
```
