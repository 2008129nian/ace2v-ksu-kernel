# OnePlus Ace 2V (PHP110) KernelSU-Next + SUSFS 内核编译

自动拉取 OnePlus MT6983 (Android 16 / 5.10) 源码，合入 KernelSU-Next 与 SUSFS 后编译，产出 AnyKernel3 卡刷包。

- 设备：OnePlus Ace 2V（PHP110 / MT6983 / Android 16 / 5.10.236）
- 源码：OnePlusOSS `oneplus/mt6983_b_16.0.0_ace_2v`（经由 WildKernels manifest 拉取）
- Root 方案：KernelSU-Next + SUSFS
- 产物：Actions Artifact（`*_AK3.zip`）与 Release

## 使用

1. 打开 Actions → `Build Ace2V KernelSU Kernel` → Run workflow（或 push 到 main）
2. 等待编译完成（首次约 40-90 分钟）
3. 下载 zip，进 TWRP/OFRP 刷入

## 前置条件

- 手机已解锁 BL
- 已备份当前 boot 分区，或准备好线刷包用于回滚

刷机有风险，自担后果。
