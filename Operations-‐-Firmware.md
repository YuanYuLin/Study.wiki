Update Firmware
```Rest
POST /redfish/v1/UpdateService/update
```
Tarfile content :
```code
MANIFEST : firmware information
image-kernel : fitimage
image-rofs : rootfs.squashfs-xz
```

## 更新步驟（草稿，待對照實機驗證）

1. 準備韌體 tar 包，內容需含 MANIFEST、image-kernel、image-rofs。
2. 以 POST 上傳 tar 包至 `/redfish/v1/UpdateService/update`。
3. 上傳後 BMC 驗證 MANIFEST 與映像內容，驗證通過後寫入並重啟套用。
4. 重啟後確認版本與開機狀態正常。

注意事項（草稿）：

- 更新過程中勿斷電。
- 上傳前先確認 tar 包為目標平台（plat_rpi1 / plat_ast2600）所建置，避免刷入錯誤平台的映像。