# (二) 安裝方式
0. 建立 bbs,bbsadm 帳號(兩者的 home/UID/GID 可以是同一個)
bbs 的 shell 該是 ~bbs/bin/bbsrf

1. 用 `bbsadm` 建立 bbs 下的目錄

2. 用 `bbsadm` 把 https://github.com/clamtestbbs/wd_pure 下的東西都抓回去,按照 (一) 的目錄擺置
```
git clone https://github.com/clamtestbbs/wd_pure && cd wd_pure && cp -r sample/bbs /home
```
3. 進 `src/include` , 編輯 `config.h` , 改成貴站的資料

4. 進 `src/lib` , `make clean all`

5. 進 `src/WD` , ~~make clean update~~ `make clean mbbsd` ( `bbsrf` 尚在修改中 :p )

6. 進 `src/SO` , `make clean;make`

7. 進 `src/util` , `make clean install`

8. ~~su bbs~~ ( `bbsrf` 尚在修改中 :p )
 `~/bin/mbbsd 8888 && telnet 0 8888` 試跑看看能不能跑

9. 編輯各種畫面 (`~bbs/etc`)

10. 隨便申請一個不存在的新 ID 後, 執行 `setuser 11111111111111111111111111111111 <該ID>`, 即可讓指定ID取得站長權限

11. 有問題請提 issue 或直接 pull request :)
