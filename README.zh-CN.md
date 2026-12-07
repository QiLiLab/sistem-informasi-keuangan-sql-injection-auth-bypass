# Sistem Informasi Keuangan 登录接口 SQL 注入导致认证绕过

[English report](README.md) · [脱敏 HTTP PoC](POC.md) · [单目标验证脚本](repro.py)

**发现日期：**2026-12-04  
**厂商：**Setiawan007  
**产品：**Sistem Informasi Keuangan  
**漏洞类型：**登录接口 SQL 注入（CWE-89）  
**受影响源码：**默认分支至提交 [`6a4a62bb36d09bcdf044af5aa2fd1b367592a761`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/commit/6a4a62bb36d09bcdf044af5aa2fd1b367592a761)  
**修复版本：**原报告未发现

本公开整理版删去了第三方域名、IP、会话 Cookie、真实用户身份、财务记录，以及包含这些信息的截图。原始 DOCX、PoC 与批量测绘脚本仅在本地留存。

## 漏洞描述

Sistem Informasi Keuangan 是 Setiawan007 开发的 PHP/MySQL 财务管理系统，提供收支、银行账户、应收应付及财务报表等功能。[`periksa_login.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/periksa_login.php) 将 `username` 直接拼入登录 SQL 查询。构造用户名可改变查询条件，在没有有效口令的情况下通过认证。

查询返回记录后，程序使用第一行数据创建会话，并根据该行的 `user_level` 跳转到 `admin/` 或 `manajemen/`。原报告记录了一处部署中跳转管理员后台的结果。其他部署返回的角色取决于查询先返回哪一行，因此不能仅凭注入认定必然获得管理员权限。

## 受影响范围

原项目未提供版本号。原报告将 2026-12-03 的默认分支提交 `6a4a62bb36d09bcdf044af5aa2fd1b367592a761` 及之前的源码列为受影响范围。2026-12-07 核查时，上游 `main` 中的登录处理代码仍相同。由于没有逐一测试历史版本，提交号比“全部版本”更准确。原报告未发现已修复版本。

部署前提是 PHP/MySQL 应用运行，且 `periksa_login.php` 可访问。部署在子目录时，路径也会随之改变。

## 技术成因

登录处理程序读取 `$_POST['username']`，将其直接置于 `SELECT * FROM user WHERE user_username='...' AND user_password='...'` 查询中，没有使用参数绑定。成功返回行后，程序用 `mysqli_fetch_assoc()` 取得首行，并将其账号与角色写入会话。完整代码见上游 [`periksa_login.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/periksa_login.php)。

上游 [`koneksi.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/koneksi.php) 的默认数据库连接使用空口令的 `root` 账号；实际部署的账号与权限可能不同。原报告提出了条件性写文件风险，但未实证写文件或远程代码执行，本整理版不将其作为已证实危害。

## 复现记录与影响

原报告记录了登录 POST 返回 HTTP 302、设置 PHP 会话 Cookie、跳转 `admin/`，并在携带会话访问后获得后台用户列表。公开的 [POC.md](POC.md) 只保留请求与响应结构，不包含目标地址、Cookie 值或真实用户资料。报告另记录了十处黑盒案例及至少十个额外独立 IP；公开版不列出这些标识或原始截图。

匿名攻击者可能获得查询首行所对应账号的会话。按该账号角色，攻击者可访问受保护的财务和账号数据，也可能修改记录。原报告中的案例到达了管理员后台。[repro.py](repro.py) 只检查操作者指定的单个目标是否出现受保护后台的跳转及会话 Cookie，不读取用户或财务数据，也不输出 Cookie。

## 本地复现

1. 在授权环境中部署受影响源码、PHP 7 和 MySQL，导入数据库并建立测试管理员账号。
2. 向本地 `periksa_login.php` 发送 [POC.md](POC.md) 中的请求。用户名中的 `#` 应编码为 `%23`。
3. 当查询首行是测试特权账号时，观察后台跳转及会话 Cookie；再与普通无效登录比较。

## 修复建议

- 使用预处理语句和绑定参数重写登录查询，统一校验输入。
- 修复后轮换可能受影响的账号口令，并核查登录与财务数据变更记录。
- 将源码默认的高权限数据库连接改为专用、最小权限账号。

## 备注

原报告在 2026-12-04 查重后将问题判定为 0Day。本仓库记录的是登录接口 SQL 注入及观察到的认证绕过，不宣称已分配 CVE，也不宣称已实现远程代码执行。

