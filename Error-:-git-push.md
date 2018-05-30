### 使用git push無法上傳，出現以下提示:

> error: failed to push some refs to 'https://github.com/s40523219/cd2018'<br>
> hint: Updates were rejected because the remote contains work that you do<br>
> hint: not have locally. This is usually caused by another repository pushing<br>
> hint: to the same ref. You may want to first integrate the remote changes<br>
> hint: (e.g., 'git pull ...') before pushing again.<br>
> hint: See the 'Note about fast-forwards' in 'git push --help' for details.<br>

### 原因:
近端與遠端數據不同步，造成無法成功推送。
### 解決辦法:
先抓取遠端最新版次，再將近端推送上去。<br>
> git pull --rebase origin <branch 分支><br>
> git push -u origin <branch 分支><br>

### 參考連結:
[https://blog.csdn.net/Ltime/article/details/70224456](https://blog.csdn.net/Ltime/article/details/70224456)