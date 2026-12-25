# yuiy

> ( ⩌ - ⩌ ) 一个网页没有什么大不了的。

这里放的是一些零散的网页小工具：调色盘、Base64 加密、加密聊天等。
它们都还在仓库里，只是现在线上发布的内容换成了 MSCS 官网。

## 目录结构

```
yuiy/
├── index.html            旧工具箱首页（仍在仓库中，线上不再作为首页发布）
├── 调色盘.html
├── jvbai.html
├── lvbai.html
├── yincang.html
├── kami.txt
├── zawu/                 杂项工具目录
│   ├── ba64.html
│   ├── p2pcaht.html
│   └── e-gao/
├── site/                 ★ MSCS 官网（线上实际发布的内容）
│   ├── index.html
│   ├── install.html
│   ├── protocol.html
│   └── assets/
└── .github/workflows/pages.yml   官网自动部署
```

## 线上地址

<https://bht1346.github.io/yuiy/>

## MSCS 官网

`site/` 目录是 **MSCS 音乐共享系统** 的官网，也是本仓库通过 GitHub Pages 实际发布的内容。

- 推送到 `main` 分支且改动命中 `site/**` 时，Actions 自动重新部署
- 发布源为 GitHub Actions，只发布 `site/` 目录，仓库根目录的其他文件不影响线上
- 深色模式跟随系统设置自适应

相关链接：

- 官网首页：<https://bht1346.github.io/yuiy/>
- 安装指南：<https://bht1346.github.io/yuiy/install.html>
- 协议文档：<https://bht1346.github.io/yuiy/protocol.html>
- 项目源码：<https://github.com/bht1346/MSCS>
- 项目 Releases：<https://github.com/bht1346/MSCS/releases>

## 接入自定义域名

1. 新建 `site/CNAME` 文件，内容写成你的域名，例如 `mscs.example.com`（一行，无多余字符）
2. 提交推送，等待 Actions 部署完成
3. 在域名服务商处添加 DNS 记录：

   | 类型 | 主机名 | 指向 |
   |---|---|---|
   | CNAME | `mscs` | `bht1346.github.io` |
   | A | `@` | `185.199.108.153`<br>`185.199.109.153`<br>`185.199.110.153`<br>`185.199.111.153` |

4. 回到仓库 **Settings → Pages**，在 Custom domain 填入同一域名，勾选 **Enforce HTTPS**

## 旧页面还能访问吗

能。它们仍在仓库里，只是不再由 Pages 发布。

如果想看某一个旧页面的源码，直接去：
<https://github.com/bht1346/yuiy/tree/main>

## 协议

本站与 [MSCS](https://github.com/bht1346/MSCS) 项目代码均以 **GPL-3.0** 协议发布。
