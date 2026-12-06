# Thunderobot-911-Air-i7-9750h

## 无线与蓝牙实验分支

- 本分支：`experimental/wireless-bluetooth-tahoe-26.7.3`，目标系统写作 macOS Tahoe 26.7.3；未在实机验证。
- 从核心 EFI 移出的 AirportItlwm 2.0.0 已恢复；这是原仓库中的上游版本，不是 AirportItlwm-Tahoe 2.0.0，不能据版本数字推断支持 Tahoe。
- 蓝牙更新为 IntelBluetoothFirmware 2.5.1 与 BlueToolFixup 2.7.2；未加入 IntelBTPatcher 或 IntelBluetoothInjector。
- 本机无线网卡为 Intel AC 9462。AirportItlwm-Tahoe 2.0.0 的公开支持列表是 AX201/AX210/AX211/BE200，不包含 AC 9462，因此本分支不构成 Tahoe 下的 Wi-Fi 可用性承诺。
- 实验配置 SHA-256：`e4e742f2175b8337b3511498a4bd2fa9131f636501e31d70d8d70b801a249245`。
- OpenCore 1.0.8 `ocvalidate` 结果为 `No issues found.`；Wi-Fi、蓝牙、睡眠唤醒、AirDrop、Handoff 和 Continuity 均未验证。

## OpenCore 1.0.8 升级记录

- 本次分支：`update/opencore-1.0.8-tahoe-26.7.3`，目标系统为 macOS Tahoe 26.7.3；尚未在本机验证。
- 引导升级至 OpenCore 1.0.8 RELEASE，补齐配置字段与 `HideVerbose`，修正 HfsPlus 文件名，合并重复的 UIScale 设置。
- 更新 Lilu 1.7.2、VirtualSMC/SMCProcessor/SMCSuperIO/SMCBatteryManager/SMCLightSensor 1.3.8、WhateverGreen 1.7.1、AppleALC 1.9.8、NVMeFix 1.1.3、USBInjectAll 0.7.5。
- CPUFriend、ECEnabler、RealtekRTL8111、VoodooPS2、VoodooI2C、HoRNDIS、NoTouchID 等机型专用驱动按原配置保留，未在无实机验证时批量替换。
- AirportItlwm 2.0.0、IntelBluetoothFirmware 2.0.0 和 BlueToolFixup 2.6.1 已从核心 EFI 移出，转入 `experimental/wireless-bluetooth-tahoe-26.7.3` 单独评估。
- 原 EFI 备份：`Backup/EFI-master-38a692357b46.zip`，SHA-256 `162eb8e7635f203a3a78b07d5473159edd229cbc4d55dd39591893618a010663`。
- 核心配置 SHA-256：`a010c7522a66741ae43b2fc1c8af82c252d5d4f29edd47356b0b4c265e5c1faa`。
- OpenCore 1.0.8 `ocvalidate` 结果为 `No issues found.`；启用路径和 Kext 文件检查通过。
- AC 9462 在 Tahoe 下的 Wi-Fi/蓝牙支持、触控板、电池、睡眠和 Continuity 均未验证。

```
Laptop model                Thunderobot 911 Air  
CPU                         Intel Core i7 9750h
Operate System              macOS Catalina + Windows 10 
Main board                  THUNDEROBOT NLAH ( HM370 Chipset )
Discret egraphics           Nvidia GeForce GTX 1650 4 GB
Integrated graphics         Intel Graphics UHD 630
Audio                       Realtek High Definition Audio (ALC255) 
Ethernet                    Realtek RTL8168H/8111H PCI Express Gigabit Ethernet
Wireless network adapter    Intel AC 9462
```

# Credits
- 宪武
- penghubinzhou
- 黑果小兵
- 帽子哥
- Rover
- 淡忘
- 歪果仁
- 官人
- Acidanthera Team
- Alexandred
- al3xtjames
- jwise

# Contribute
本子的配置我会一直维护下去，也希望更多的人和我一起维护完善，同型号的朋友可以进我的群，共同交流学习。
![](https://raw.githubusercontent.com/athlonreg/Thunderobot-911-Air-i7-9750h/master/CLOVER/CLOVER/misc/qqgroup.png)
