# Intel I225-V 修复教程
> **免责声明**：此修复可能需要将自定义固件刷入英特尔 I225-V 以太网控制器的 EEPROM。 对于在此过程中可能发生的任何硬件故障，我概不负责 - 请自行承担执行以下指南的风险！

## 技术背景
此主板上使用的 Intel I225-V 的网卡固件包含不正确的子系统 ID 和子系统供应商 ID。 Vendor-ID（Intel 的 `8086` ）也用作 Subsystem-Vendor-ID（而不是 `1458` ），并且 Subsystem-ID 仅包含零而不是正确的值（`E000` ）。

下面的屏幕截图以十六进制代码显示了 I225MOD 二进制文件的文件头。 以绿色突出显示的值是为了使控制器再次工作而更改的值：

<img width="554" alt="I225VEE" src="https://user-images.githubusercontent.com/76865553/166050133-ff5ec23e-68af-439f-af07-81c32f7ebe76.png">



### 使用 `OpenShell` 刷新网卡固件
1. 从 `OpenCore` 引导界面，选择 `OpenShell` 进入
2. 输入： `fs0:` 然后按 `Enter` 改变成当前可操作的磁盘
2. 输入：`cd \EFI\OC\Tools`，回车
3. 输入： `eeupdate64e /gui` ，回车
5. 选择 `Intel(R) Ethernet Controller I225-V` 回车</br>![06143155](https://user-images.githubusercontent.com/76865553/162020889-a98abf45-6f58-4c96-a7d3-ffb743895b16.png)
6. 在下一屏选择：`Raw EEPROM - Extended`:</br>![06143203](https://user-images.githubusercontent.com/76865553/162020929-65ff5300-0838-4b6f-a26c-2401274b6b10.png)
7. 按 `F3` 转储现有的网卡固件到当前位置；
8. 输入文件名：比如 `I225.Orig` ，然后回车；它不会出现任何的提示信息，不确定的话，可以在转储后输入命令： `ls` 检查下文件是否生成成功；</br>![06143217_01](https://user-images.githubusercontent.com/76865553/162021033-ec75129f-4f4b-48f6-8403-2fc37f75446d.png)
9. 接下来，按 `F4` 读取网卡固件:</br>![06143217_02](https://user-images.githubusercontent.com/76865553/162021068-d4102c40-94e8-42f5-bc83-85605019ae0c.png)
10. 对话框内输入： `225` ，然后 `回车` , 会弹出警告信息：大意是 `刷固件时保留原来的 MAC 地址（你会被问到）`，选择 `Yes` 回车；
11. 按 `ESC` 退出，同时它会让你确认是否保存，选择 `Yes` 回车；
12. 重启系统，进入 `macOS` 

如果一切都正确，您现在应该可以使用 Internet 连接。 您可能需要在`系统偏好设置`  -> `网络` 下再次删除并添加网络适配器。

## 资源引用及鸣谢
- [**Custom Firmware and Guide**](https://www.hackintosh-forum.de/forum/thread/56123-l%C3%B6sung-f%C3%BCr-i225-v-v2-problem-auf-z490-plattform-vornehmlich-gigabyte-boards-unte/) by badbrain. Translated from german and modified by me.
- [**MacAbe**](https://www.insanelymac.com/forum/topic/352281-intel-i225-v-on-ventura/?do=findComment&comment=2786836) for the SSDT-I225-V.aml
