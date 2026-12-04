# qiniu-backup

把一个目录每天打包上传到七牛对象存储，并只保留该前缀下最近若干次上传。空间名、AK/SK、备份目录、匹配后缀、对象前缀和保留个数都在配置文件里。

## 安装

添加这个 marketplace，再安装插件：

```bash
grok plugin marketplace add yangjinlongpk/qiniu-backup
grok plugin install qiniu-backup --trust
```

也可以把 `plugins/qiniu-backup/skills/qiniu-backup` 复制到 `~/.grok/skills/qiniu-backup`。

使用 `/qiniu-backup`。配置示例在 `references/qiniu-backup.env.example`。不要把填好的 AK/SK 提交进仓库。
