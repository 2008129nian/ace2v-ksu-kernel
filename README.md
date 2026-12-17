# OnePlus Ace 2V (PHP110) KernelSU-Next + SUSFS 内核

自动拉取 OnePlus MT6983 (Android 16 / 5.10.236) 源码，合入 KernelSU-Next 与 SUSFS，产出 AnyKernel3 卡刷包。

- 设备：OnePlus Ace 2V（PHP110 / MT6983 / Android 16）
- 源码：OnePlusOSS `oneplus/mt6983_b_16.0.0_ace_2v`
- Root：KernelSU-Next + SUSFS
- 产物：Actions 里的 `*_AK3.zip` / Release

## 使用

1. Actions → `Build Ace2V KernelSU Kernel` → Run workflow
2. 等编译完成
3. 下载 zip，进 TWRP/OFRP 刷入

## 前置

- 已解锁 BL
- 已备份 boot 分区 / 备好线刷包回滚

刷机有风险，自担后果。
