
# Baikal Appliance

Baikal CalDAV/CardDAV appliance，以 Alpine Linux 與 QCOW2 磁碟映像提供，可匯入 Proxmox VE 或其他支援 QCOW2 的虛擬化平台。

## 功能

- Nginx、PHP-FPM 與 Baikal
- Avahi mDNS，可透過 `baikal.local` 連線（用戶端網路需支援 mDNS）
- QEMU Guest Agent

## 使用預建映像

以下步驟假設你已取得 `baikal-appliance-v0.13.0.qcow2`。若要自行安裝，請參閱下方的「從頭安裝」。

在 Proxmox VE 匯入映像：

- 建立 VM 並記下 VM ID；建議使用 VirtIO 網路介面，並連接可上網的 bridge。
- 將映像上傳至 Proxmox 主機，執行以下命令，並替換 VM ID、映像路徑及儲存區名稱：

```sh
qm importdisk <VMID> baikal-appliance-v0.13.0.qcow2 <STORAGE>
```

- 在 VM 的 Hardware 將匯入後的 Unused Disk 加入為磁碟，設定開機順序；在 Options 啟用 QEMU Guest Agent。
- 啟動 VM，從主控台登入並完成初始設定。

本映像已安裝 QEMU Guest Agent 並設為開機啟動；仍須在 Proxmox VE 的 VM 選項中啟用此功能。

## 初次設定

- 系統帳號：`root`
- 預設密碼：`root`

映像的 root 預設密碼為"root"。請只在隔離的初次設定環境使用；登入後立即執行 `passwd` 設定強密碼。在確認存取安全前，不要將 VM 暴露於不受信任的網路。安裝腳本不會安裝或啟用 SSH，請使用虛擬化平台的主控台。

VM 取得網路位址後，使用瀏覽器開啟 `http://<VM-IP>/` 完成 Baikal 初始設定。預設主機名稱為 `baikal`；用戶端網路支援 mDNS 時，也可開啟 `http://baikal.local/`。

## 從頭安裝

若要自行建置映像，請依照[建立虛擬機](docs/create_vm.md)操作。在 Alpine Linux VM 中以 root 執行安裝腳本：

```sh
sh /mnt/shared/full_install.sh
```

可選擇自訂 VM 主機名稱；支援 mDNS 的網路通常可透過 `<名稱>.local` 連線：

```sh
BAIKAL_HOSTNAME=calendar sh /mnt/shared/full_install.sh
```

安裝腳本預設從 Baikal 官方 GitHub Releases 下載版本 `0.13.0`，並設定 Nginx、PHP-FPM、Avahi 和 QEMU Guest Agent。建置完成後可從 VM IP 或主機名稱開啟網頁，完成 Baikal 初始設定。

日常管理、SSH 設定及手動安裝方式請參閱[安裝與管理 Baikal](docs/manage_baikal.md)。

`scripts/clean.sh` 僅供製作映像前清理使用：會清除暫存檔與日誌、填滿剩餘磁碟空間，最後關閉 VM。它會停止服務並關機，請勿在日常運作中的 VM 執行。

## 上游來源與致謝

本專案使用並感謝以下上游專案及其維護者、貢獻者：

- [Alpine Linux](https://www.alpinelinux.org/)：提供本 appliance 使用的 Linux 發行版。可從[官方套件索引](https://pkgs.alpinelinux.org/)查詢套件，並在 [Alpine aports 原始碼庫](https://gitlab.alpinelinux.org/alpine/aports)查看套件建置配方。
- [Baïkal](https://github.com/sabre-io/Baikal)：由 sabre-io 維護的 CalDAV/CardDAV 伺服器。本專案安裝 Baïkal 0.13.0，來源碼與版本檔案請見 [Baïkal 原始碼庫](https://github.com/sabre-io/Baikal)及 [0.13.0 發行頁](https://github.com/sabre-io/Baikal/releases/tag/0.13.0)。

本專案負責 appliance 的整合與設定；上游軟體仍由各自的作者及維護團隊持有，並依其各自授權發行。本專案與 Alpine Linux 或 Baïkal 維護團隊沒有隸屬關係。散布包含上游軟體的映像時，請一併確認各元件的授權及聲明要求。

## 授權

本 repository 附有 GNU GPL 第 3 版授權，詳見 [LICENSE](LICENSE)。發佈包含 Baikal、Alpine Linux 或其他套件的映像前，也請確認並附上各上游元件適用的授權與聲明。
