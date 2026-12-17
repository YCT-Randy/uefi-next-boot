# 從 Windows 指定下次開機進入 Ubuntu 20.04 或 22.04

這份操作手冊適用於目前這台電腦。從 **Ubuntu 22.04** 開始操作，依序複製並執行下方每一格指令。看到錯誤先停在該步確認。

| 分割區 | 用途 |
| --- | --- |
| `/dev/sdb1` | Ubuntu 的 EFI 系統分割區，掛載在 `/boot/efi`，存放開機程式 |
| `/dev/sdb3` | Ubuntu 20.04 |
| `/dev/sdb6` | Ubuntu 22.04 |

原本的 `Boot0003 ubuntu` 會開啟共用的 GRUB 選單。這次會加兩個各自對應一套 Ubuntu 的 UEFI 項目，原本的 GRUB 選單可以用來手動選擇系統。

## 1. 確認環境與開機檔

確認 `/boot/efi` 的來源是 `/dev/sdb1`，檔案系統是 `vfat`。下列安裝指令依這個裝置名稱填寫。

```shell
findmnt -no SOURCE,FSTYPE --target /boot/efi
```

確認 Secure Boot 顯示 `SecureBoot disabled`。這兩個自製的 GRUB 開機檔適用於目前這個狀態。

```shell
mokutil --sb-state
```

檢查已準備的開機檔。若暫存檔已被清除，先在同一個終端機完成文末的「重新產生開機檔」，再回來檢查與安裝。

```shell
ls -lh "${boot_files_dir:-/tmp/uefi-ubuntu.9XdogU}"/ubuntu-{20.04,22.04}.efi
```

查看並記下目前的 `BootOrder`。這台電腦先前查到的是 `0000,0003`，依序為 Windows Boot Manager 和原本的 Ubuntu。

```shell
sudo efibootmgr -v
```

## 2. 安裝並登記兩個開機入口

建立專用目錄。如果顯示目錄已存在，先查看內容再決定是否繼續。

```shell
sudo mkdir /boot/efi/EFI/ubuntu-direct
```

複製兩個開機檔。

```shell
sudo install -m 0644 "${boot_files_dir:-/tmp/uefi-ubuntu.9XdogU}"/ubuntu-{20.04,22.04}.efi /boot/efi/EFI/ubuntu-direct/
```

登記 Ubuntu 20.04。

```shell
sudo efibootmgr --create-only --disk /dev/sdb --part 1 --label 'Ubuntu 20.04' --loader '\EFI\ubuntu-direct\ubuntu-20.04.efi'
```

登記 Ubuntu 22.04。

```shell
sudo efibootmgr --create-only --disk /dev/sdb --part 1 --label 'Ubuntu 22.04' --loader '\EFI\ubuntu-direct\ubuntu-22.04.efi'
```

確認清單多出兩筆並記下各自的 `Boot` 編號。`--create-only` 建立項目供測試，平常使用的 `BootOrder` 仍應與前一步記錄一致。

```shell
sudo efibootmgr -v
```

## 3. 逐一測試

在 Ubuntu 終端機貼上這格，再依提示輸入 **Ubuntu 20.04** 的四碼編號。例如，`Boot0004* Ubuntu 20.04` 就輸入 `0004`。

```shell
read -r -p '請輸入目標 Ubuntu 的四碼 Boot 編號：' boot_id
```

在同一個終端機設定下一次開機。這個設定只使用一次。

```shell
sudo efibootmgr --bootnext "$boot_id"
```

確認 `BootNext` 是剛才輸入的編號。

```shell
sudo efibootmgr
```

儲存手邊工作，再從桌面選單手動重新啟動。進入 Ubuntu 後，查實際版本是否為 `VERSION_ID="20.04"`。

```shell
cat /etc/os-release
```

在 Ubuntu 20.04 中重做本節，這次輸入 **Ubuntu 22.04** 的編號。重開後確認 `VERSION_ID="22.04"`。

## 4. 從 Windows 測試

在 Windows，以**系統管理員身分**開啟終端機，查看韌體清單。

```powershell
bcdedit /enum firmware
```

如果有 `Ubuntu 20.04` 和 `Ubuntu 22.04`，開啟本專案的 Windows 程式，各選一次並確認重開後的實際版本。若 Windows 沒列出兩筆，先回 Ubuntu 執行 `sudo efibootmgr -v`，確認韌體仍保有這兩個項目，並記下輸出供後續排查。

## 重新產生開機檔

暫存檔仍在時可以跳過本節。若需要重建，以下指令只建立暫存檔。這兩份設定使用各版本自己分割區上的核心及 `initrd` 連結，核心版本號無須寫入開機檔。

```shell
boot_files_dir=$(mktemp -d /tmp/uefi-ubuntu.XXXXXX)
```

```shell
cat > "$boot_files_dir"/ubuntu-20.04.cfg <<'EOF'
set default=0
set timeout=0
menuentry 'Ubuntu 20.04' {
    if search --no-floppy --fs-uuid --set=root 6a20cad2-7dda-4aec-b64c-aa19382903f1; then
        linux /boot/vmlinuz root=UUID=6a20cad2-7dda-4aec-b64c-aa19382903f1 ro quiet splash
        initrd /boot/initrd.img
    fi
}
EOF
```

```shell
cat > "$boot_files_dir"/ubuntu-22.04.cfg <<'EOF'
set default=0
set timeout=0
menuentry 'Ubuntu 22.04' {
    if search --no-floppy --fs-uuid --set=root 6f232d27-445a-4129-b2b7-040461b604d0; then
        linux /boot/vmlinuz root=UUID=6f232d27-445a-4129-b2b7-040461b604d0 ro quiet splash
        initrd /boot/initrd.img
    fi
}
EOF
```

```shell
grub-script-check "$boot_files_dir"/ubuntu-20.04.cfg
```

```shell
grub-script-check "$boot_files_dir"/ubuntu-22.04.cfg
```

```shell
grub-mkstandalone --format=x86_64-efi --themes="" --locales="" --compress=no --modules="part_gpt ext2 search_fs_uuid linux" --output="$boot_files_dir"/ubuntu-20.04.efi boot/grub/grub.cfg="$boot_files_dir"/ubuntu-20.04.cfg
```

```shell
grub-mkstandalone --format=x86_64-efi --themes="" --locales="" --compress=no --modules="part_gpt ext2 search_fs_uuid linux" --output="$boot_files_dir"/ubuntu-22.04.efi boot/grub/grub.cfg="$boot_files_dir"/ubuntu-22.04.cfg
```
