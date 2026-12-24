## 發布說明
適用於 Sony Xperia XZ1 (Poplar) 的 LineageOS 24.0（Android 17），使用 4.19 核心。

如果發現下方未列出的問題，請盡快回報。修正任何問題都需要 log 檔（最好同時提供 dmesg 和 logcat）。

這是我第一次在 XDA 發布，有任何問題歡迎直接找我討論。

## 支援機型
- G8342（XZ1 Dual）
- G8341（XZ1）
- 701SO（XZ1，SoftBank）
- SOV36（XZ1，au）
- SO-01K（XZ1，docomo）

## 功能
- 相機：Sony 原廠相機（不含 Sound Photo 和 ArtFilter Photo）
- 內建 KernelSU-Next
- 自動偵測 NFC 版本：日版與國際版
- Linux 核心：4.19.325
- 效能調校（調整 CPU、GPU 的電壓頻率曲線）
- OpenEUICC（實體 eSIM 卡管理 app）

## 效能調校
**這是測試版 app。** 入口在設定 > 系統 > 效能調校，可調整 CPU、GPU 的電壓頻率曲線。

檔位：
- 原廠：原廠電壓與頻率
- 省電（不超頻）：只降壓，不超頻（預設）
- 省電（降壓加超頻）：降壓並開啟超頻
- 自訂：拖曳曲線上的點，逐點調整電壓

注意事項：
- 行為與介面之後可能調整
- 如果遇到顯示異常或崩潰，可以試試切回原廠檔位

## 已測試可用
- 相機：Sony 原廠相機，包含 960 fps 超慢動作
- 指紋
- 充電
- Wi-Fi
- 4G（行動數據）
- VoLTE / VoWiFi（要使用 VoLTE / VoWiFi，建議先在原廠 ROM 確認可用，再刷入本 ROM；內建的 mbn 切換目前還有很多問題）
- 音訊

## 已測試機型
- 701SO
- 其他機型尚未完整測試，歡迎各機型使用者回報

## 已知問題
- 等待回報

## 安裝方式
1. 解鎖 bootloader。
2. 刷入 OrangeFox recovery，或 ROM zip 內附的 Lineage Recovery（OrangeFox 有問題時，請改用 Lineage Recovery）。
3. 清除資料。若無法開機，請在 recovery 格式化 DATA，或執行 fastboot -w。
4. 刷入 ROM zip。
5. 刷入 GApps（選用），然後重新開機。

## 下載
- ROM：https://github.com/h0353914-yoshino/lineageos-releases/releases
- Recovery（OrangeFox）：https://github.com/h0353914-yoshino/lineageos-releases/releases/tag/orangefox-R12.0-20261212
- GApps：如有需要，推薦使用 NikGapps：https://nikgapps.com/downloads 。最好在第一次開機前刷入

## 贊助
如果你喜歡這個 ROM，可以到 Ko-fi 贊助我：https://ko-fi.com/I1N52CTZ4B

## 原始碼
- 核心：https://github.com/h0353914-yoshino/android_kernel_sony_msm8998/tree/lineage-24.0
- Device tree（poplar）：https://github.com/h0353914-yoshino/android_device_sony_poplar/tree/lineage-24.0
- Device tree（common）：https://github.com/h0353914-yoshino/android_device_sony_yoshino-common/tree/lineage-24.0
- Vendor（poplar）：https://github.com/h0353914-yoshino/proprietary_vendor_sony_poplar/tree/lineage-24.0
- Vendor（common）：https://github.com/h0353914-yoshino/proprietary_vendor_sony_yoshino-common/tree/lineage-24.0
- 相機：https://github.com/h0353914-yoshino/android_vendor_sony_camera/tree/lineage-24.0
- Local manifests：https://github.com/h0353914-yoshino/local-manifests/blob/main/lineage-24.0.xml

## 上游參考
- Device tree（common）：https://github.com/sony-msm89xx-development/android_device_sony_yoshino-common/tree/lineage-22.2
- Device tree（poplar）：https://github.com/sony-msm89xx-development/android_device_sony_poplar/tree/lineage-22.2
- Vendor（poplar）：https://github.com/sony-msm89xx-development/proprietary_vendor_sony_poplar/tree/lineage-22.2
- Vendor（common）：https://github.com/sony-msm89xx-development/proprietary_vendor_sony_yoshino-common/tree/lineage-22.2
- 核心：https://github.com/sony-msm89xx-development/android_kernel_sony_msm8998/tree/lineage-22.2
- 核心：https://github.com/ederevx/android_kernel_qcom_msm8998-4-19/tree/msm8998

## 貢獻者
h0353914、log1cs、ederekun、jpark7420（OTA 更新）

## 問題回報
如果有任何問題，請盡快回報。修正任何問題都需要 log 檔（最好同時提供 dmesg 和 logcat）。

## ROM 資訊
- ROM 系統版本：Android 17
- ROM 核心：Linux 4.19

## 版本
- 狀態：穩定版
- 目前穩定版：2026/12/24
