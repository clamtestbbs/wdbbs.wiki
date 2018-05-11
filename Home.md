# 可安裝的環境：

FreeBSD 11.1-RELEASE , GNU/Linux 各發行版 , Cygwin on Windows 10

# 所需套件

請先安裝以下套件：

```
bmake
clang
libncurses-dev 或 lib32ncurses-dev
```
若部分平臺(如：CentOS、Cygwin)沒有提供 bmake 套件，

可自行至 http://crufty.net/ftp/pub/sjg/ 下載最新版本的 bmake，

並在資料夾下以 root 執行 `./bootstrap && ./bootstrap op=install` 來安裝

# 安裝方式

0. 建立 bbs,bbsadm 帳號(兩者的 home/UID/GID 可以是同一個)
bbs 的 shell 請另外改成 ~bbs/bin/bbsrf2

1. 用 `bbsadm` 建立 bbs 下的目錄

2. 用 `bbsadm` 把 https://github.com/clamtestbbs/wdbbs 下的東西都抓回去,按照 (一) 的目錄擺置
```
git clone https://github.com/clamtestbbs/wdbbs && cd wdbbs && cp -r sample/bbs /home/
```
3. 複製 `sample/wdbbs.conf` 到上層的主目錄 , 編輯 `wdbbs.conf` , 改成貴站的資料

4. 進 `lib` , `bmake clean all`

5. 進 `WD` , `bmake clean all install`

6. 進 `src/SO` , `bmake clean all install`

7. 進 `src/util` , `bmake clean all install`

8. 回到主目錄 , `bmake clean`

9. `su bbs` 或是 `~/bin/mbbsd 8888 && telnet 0 8888` 試跑看看能不能跑

10.  編輯各種畫面 (`~bbs/etc`)

11. 隨便申請一個不存在的新 ID 後, 執行 `setuser 11111111111111111111111111111111 <該ID>`, 即可讓指定ID取得站長權限

12. 有問題請提 issue 或直接 pull request :)

* 以上文件參考自 風與塵埃的對話( telnet://wdbbs.net ) 電子布告欄 WD_DOC 看板的發布資料加以修改。