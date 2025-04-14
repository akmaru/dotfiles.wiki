# TIPS on Windows
## Windows Terminal

ターミナルとしては[Windows Terminal](https://github.com/microsoft/terminal)を使うのが良い。

### Microsoft Storeが制限されている & 管理者権限がない場合
[Microsoft Storeからダウンロードする方法が推奨されている](https://github.com/microsoft/terminal?tab=readme-ov-file#microsoft-store-recommended)が、特に組織管理下のWindowsを利用する場合には、この方法が取れない場合がある。その場合のinstall方法を下記に示しておく。

#### 方法1. Package Manager経由でのinstall

Package Managerが利用できるのであれば、Packageとしてinstallする方法がある。

特別な事情がなければ [winget経由でinstallする](https://github.com/microsoft/terminal?tab=readme-ov-file#via-windows-package-manager-cli-aka-winget)のが良い。

#### 方法2. msibundleでのinstall

wingetでのinstallも出来ない場合、[msibundle形式のApp Installer](https://github.com/microsoft/terminal?tab=readme-ov-file#installing-windows-terminal-canary)を実行してinstallする方法がある。[Releases](https://github.com/microsoft/terminal/releases)に各versionのassetsがあるので、インストールしたいバージョンのInstallerをダウンロードすること。

GUIからでもinstall出来るが、Powershellからも下記コマンドでinstallできる。

```sh
Add-AppPackage .\Microsoft.WindowsTerminal_<version>.msixbundle
```

### References 

* [Microsoft Storeを使わずにWindows Terminalをインストールするための備忘録](https://qiita.com/y-vectorfield/items/502d0506cfbdd28813b8)


## Font

TBD.