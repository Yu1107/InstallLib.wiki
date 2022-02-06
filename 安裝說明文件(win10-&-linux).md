# Welcome to the InstallLib wiki!

說明: 原電腦已有win10系統，另安裝linux系統於同一硬碟。


### win10
1. **製作linux開機碟**
    > 1. 至官網選擇[linux](https://ubuntu.com/download/desktop)安裝版本的iso檔案
    > 2. 下載[rufus燒錄軟體](https://rufus.ie/zh_TW/)
    > 3. 開啟rufus軟體並選擇步驟一的iso檔案燒錄即可
2. **磁碟分割**: 劃分未分配空間給linux系統
    > 1. 按下左下方win icon並輸入**電腦管理**
    > 2. 並在左方選單找到**存放裝置**選擇**磁碟管理**
    > 3. 選擇要壓縮的磁碟，輸入需要分配的空間大小(註:不用擔心，只會壓縮電腦沒有使用的部分)
3. **bios設定**: 關閉快速啟動、選擇光碟或usb啟動方式
    > 1. 選擇code檔案中的機碼檔並安裝(註:如果安裝機碼會害怕的話，可參考連結其他方式[Turn Off Fast Startup](https://www.intowindows.com/how-to-turn-on-or-off-fast-startup-in-windows-10/))
    > 2. 並在左方選單找到**存放裝置**選擇**磁碟管理**

### linux
1. 安裝至安裝類型時，須注意選擇**其他選項**(手動進行分割槽)。(註:單系統可選擇**安裝Ubuntu的選項**)
2. 磁碟分割可以看到剛才在win10切出來的空間，按下左下新增+選項建立分區:
    > 1. 掛載點/swap,大小8G,用於交換空間
    > 2. 掛載點EFI,大小500MB,用於EFI系統分割槽
    > 3. 掛載點/,大小20G,用於Ext4日誌檔案
    > 4. 掛載點/home,大小剩餘空間,用於Ext4日誌檔案

### Nvidia driver
