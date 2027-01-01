# 灯下笔记 · 云端数据仓库

本仓库同时承担「灯下笔记」个人博客的云端数据库与云端文件存储。

## 目录结构

| 路径 | 作用 |
| --- | --- |
| `db/articles.json` | 文章集合（id / slug / title / summary / content(Markdown) / tags / cover / createdAt / updatedAt / status / pinned） |
| `db/profile.json` | 站点信息、作者资料与关于页面 Markdown |
| `db/auth.json` | 加密后的管理员登录凭据（密码派生密钥 AES-256-GCM 加密，不含明文密码或 token） |
| `storage/` | 文章封面、插图与附件，通过 jsDelivr CDN 对外分发 |

## 读取地址

- 文章：`https://raw.githubusercontent.com/bhaltair/blog-theme-data/main/db/articles.json`
- 站点配置：`https://raw.githubusercontent.com/bhaltair/blog-theme-data/main/db/profile.json`
- 文件 CDN：`https://cdn.jsdelivr.net/gh/bhaltair/blog-theme-data@main/storage/<文件名>`

## 管理

登录博客后可在浏览器中新建/编辑/删除文章、上传图片与附件，每次写入都会以 Git commit 形式留下记录，可随时回滚。

轮换管理员密码或写入凭据：

```bash
GITHUB_TOKEN=<仅授权本仓库的 fine-grained PAT> ADMIN_PASSWORD='新密码' node scripts/setup-auth.mjs
# 将新生成的 db/auth.json 推送到本仓库
```
