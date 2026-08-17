# DeepSeek Harness Windows 一键启动教程

本教程记录如何在 Windows 上安装 DeepSeek Harness，并把它配置成类似 Claude Code 的使用体验：

- 首次安装 DeepSeek Harness
- 遇到 `ECOMPROMISED / Lock compromised` 时的处理方法
- 使用 `dsh web` 启动 Harness Web UI
- 创建 `deepseek.exe` 启动器
- 在 Windows 文件资源管理器地址栏输入 `deepseek`，自动启动 Harness 并打开浏览器

> 本教程适用于 Windows PowerShell。

---

## 1. 检查 Node.js 和 npm

打开 PowerShell：

```powershell
node -v
npm -v
```

例如：

```text
v24.14.0
11.9.0
```

只要 Node.js 和 npm 能正常输出版本号，就可以继续。

---

## 2. 安装 DeepSeek Harness

DeepSeek Harness 可以通过 npm 安装。

推荐直接全局安装：

```powershell
npm install -g @deepseek-ai/dsh
```

安装完成后测试：

```powershell
dsh web
```

正常情况下 Harness 会启动 Web 服务。

浏览器访问：

```text
http://localhost:3080
```

即可进入 DeepSeek Harness Web UI。

---

## 3. 如果 npx 报 ECOMPROMISED

如果使用：

```powershell
npx @deepseek-ai/dsh web
```

出现：

```text
npm error code ECOMPROMISED
npm error Lock compromised
```

可以直接绕开 `npx`，使用全局安装：

```powershell
npm install -g @deepseek-ai/dsh
```

然后：

```powershell
dsh web
```

如果仍然怀疑 npm 缓存有问题，可以执行：

```powershell
npm cache clean --force
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\npm-cache\_npx" -ErrorAction SilentlyContinue
npm cache verify
```

然后重新安装。

---

## 4. 为什么要做 `deepseek` 启动器

默认情况下，每次使用 Harness 都需要打开 PowerShell，再执行：

```powershell
dsh web
```

如果已经习惯 Claude Code 的方式：

```text
claude
```

我们也可以给 DeepSeek Harness 做一个类似的入口：

```text
deepseek
```

最终效果：

```text
文件资源管理器地址栏
        ↓
输入 deepseek
        ↓
启动 DeepSeek Harness
        ↓
自动打开浏览器
        ↓
http://localhost:3080
```

---

## 5. 创建 `deepseek.exe`

首先确认 npm 的全局目录：

```powershell
npm config get prefix
```

一般会输出：

```text
C:\Users\你的用户名\AppData\Roaming\npm
```

然后在 PowerShell 中完整执行下面的代码：

```powershell
$code = @'
using System;
using System.Diagnostics;
using System.IO;
using System.Threading;

public class Program
{
    [STAThread]
    public static void Main()
    {
        string dsh = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
            "npm",
            "dsh.cmd"
        );

        if (!File.Exists(dsh))
        {
            Process.Start(new ProcessStartInfo
            {
                FileName = "cmd.exe",
                Arguments = "/k echo Cannot find dsh.cmd",
                UseShellExecute = true
            });
            return;
        }

        Process.Start(new ProcessStartInfo
        {
            FileName = dsh,
            Arguments = "web",
            UseShellExecute = true,
            WindowStyle = ProcessWindowStyle.Minimized
        });

        Thread.Sleep(3000);

        Process.Start(new ProcessStartInfo
        {
            FileName = "http://localhost:3080",
            UseShellExecute = true
        });
    }
}
'@

$temp = "$env:TEMP\deepseek_simple.exe"

Remove-Item $temp -Force -ErrorAction SilentlyContinue

Add-Type `
    -TypeDefinition $code `
    -OutputAssembly $temp `
    -OutputType WindowsApplication

Copy-Item $temp "$env:APPDATA\npm\deepseek.exe" -Force
```

执行完成后，应该会生成：

```text
C:\Users\你的用户名\AppData\Roaming\npm\deepseek.exe
```

---

## 6. 注册 Windows App Paths

仅仅生成 `.exe` 后，文件资源管理器地址栏不一定会把 `deepseek` 当成程序执行。

因此还需要注册 Windows 的 `App Paths`。

继续执行：

```powershell
$key = "HKCU:\Software\Microsoft\Windows\CurrentVersion\App Paths\deepseek.exe"

New-Item -Path $key -Force | Out-Null

Set-Item `
    -Path $key `
    -Value "$env:APPDATA\npm\deepseek.exe"
```

这里使用的是当前用户注册表：

```text
HKEY_CURRENT_USER
```

因此通常不需要管理员权限。

---

## 7. 测试

先在 PowerShell 中输入：

```powershell
deepseek
```

如果正常，会发生：

1. DeepSeek Harness 启动
2. Harness 命令行窗口最小化
3. 默认浏览器打开
4. 自动访问：

```text
http://localhost:3080
```

然后打开任意 Windows 文件资源管理器窗口。

点击地址栏，输入：

```text
deepseek
```

回车。

如果 Harness 正常启动并自动打开浏览器，则配置完成。

---

## 8. 以后怎么使用

以后不再需要重复安装：

```powershell
npm install -g @deepseek-ai/dsh
```

只需要：

```text
deepseek
```

即可。

使用流程：

```text
开机
 ↓
打开文件资源管理器
 ↓
地址栏输入 deepseek
 ↓
DeepSeek Harness 启动
 ↓
浏览器自动打开 localhost:3080
```

---

## 9. Harness 工作区说明

需要注意：DeepSeek Harness Web UI 的 Workspace 与 Claude Code 的当前目录机制并不完全相同。

Claude Code 通常可以在某个文件夹中直接运行：

```text
claude
```

然后自动把当前目录作为项目目录。

但 DeepSeek Harness Web UI 中，Workspace 是 Web UI 自己维护的工作区。

因此本教程最终选择最稳定、最简单的方式：

```text
deepseek
```

只负责：

- 启动 Harness
- 自动打开浏览器

工作区在 Harness Web UI 中手动选择。

这样可以避免额外修改 Harness 内部 Workspace 逻辑。

---

## 10. 关闭 Harness

浏览器页面只是前端。

真正运行 Harness Web 服务的是后台的命令行进程。

如果只关闭浏览器：

```text
Harness 服务仍然运行
```

如果关闭 Harness 对应的终端窗口：

```text
Harness Web 服务停止
```

此时：

```text
http://localhost:3080
```

将无法访问。

下一次使用时重新输入：

```text
deepseek
```

即可。

---

## 11. 删除 `deepseek` 启动器

如果以后不想使用这个启动器，可以执行：

```powershell
Remove-Item "$env:APPDATA\npm\deepseek.exe" -Force -ErrorAction SilentlyContinue
```

然后删除注册表入口：

```powershell
$key = "HKCU:\Software\Microsoft\Windows\CurrentVersion\App Paths\deepseek.exe"
Remove-Item $key -Recurse -Force -ErrorAction SilentlyContinue
```

如果还需要卸载 DeepSeek Harness：

```powershell
npm uninstall -g @deepseek-ai/dsh
```

---

## 最终效果

配置完成后，可以把 DeepSeek Harness 当作一个本地应用使用：

```text
Claude Code
    ↓
claude

DeepSeek Harness
    ↓
deepseek
```

其中 `deepseek` 会自动完成：

```text
启动 dsh web
     ↓
等待 Web 服务启动
     ↓
打开默认浏览器
     ↓
进入 http://localhost:3080
```

这就是整个 Windows 一键启动配置流程。
