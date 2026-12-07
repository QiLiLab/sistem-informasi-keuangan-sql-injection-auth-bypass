# SQL Injection Authentication Bypass in Sistem Informasi Keuangan

[中文报告](README.zh-CN.md) · [Redacted HTTP proof of concept](POC.md) · [Single-target verification script](repro.py)

**Discovery date:** 2026-12-04  
**Vendor:** Setiawan007  
**Product:** Sistem Informasi Keuangan  
**Weakness:** SQL injection in the login handler (CWE-89)  
**Affected source snapshot:** `main` through commit [`6a4a62bb36d09bcdf044af5aa2fd1b367592a761`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/commit/6a4a62bb36d09bcdf044af5aa2fd1b367592a761)  
**Fixed release:** None identified in the source report

This publication copy omits third-party hostnames and IP addresses, session cookies, real user identities, financial records, and screenshots containing those details. The original DOCX, raw PoC, and bulk-scanning script are retained locally and are not part of this repository.

## Summary

Sistem Informasi Keuangan is an open-source PHP/MySQL application for recording income, expenses, bank accounts, receivables, payables, and financial reports. Its [`periksa_login.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/periksa_login.php) login handler inserts the submitted `username` directly into a SQL string. A crafted username can change the query predicate and bypass the password check without valid credentials.

When the query returns one or more rows, the handler fetches the first row and builds a session from that account's `user_id`, `user_username`, and `user_level`. It redirects to `admin/` if that row has the `administrator` role, or to `manajemen/` if it has the `manajemen` role. The source report records an administrator redirect and session on a tested deployment. The role obtained on another deployment depends on the row returned first; administrator access is therefore not guaranteed by the injection alone.

## Affected versions and status

The project does not publish numbered releases in the source report. The report identifies the default branch through commit `6a4a62bb36d09bcdf044af5aa2fd1b367592a761` (2026-12-03) as affected. The login handler was unchanged in the upstream `main` tree checked on 2026-12-07. Earlier snapshots were not individually tested, so the concrete affected identifier is the source commit rather than an asserted release range. No patched release was identified.

Deployment conditions: the application is running with PHP and MySQL, and its `periksa_login.php` endpoint is reachable. The endpoint may be in the web root or a subdirectory, depending on deployment.

## Root cause

The login handler performs the equivalent of:

```php
$username = $_POST['username'];
$password = md5($_POST['password']);
$login = mysqli_query($koneksi, "SELECT * FROM user WHERE user_username='$username' AND user_password='$password'");
```

The submitted username is not bound as a parameter or escaped before the query is executed. The code checks whether any rows were returned and then uses `mysqli_fetch_assoc($login)` to select the account for the session. Source: [`periksa_login.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/periksa_login.php).

The source repository's [`koneksi.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/koneksi.php) contains a default MySQL connection using the `root` account with an empty password. Actual deployment credentials and database permissions may differ. The report discusses file-write escalation as a conditional possibility, but did not demonstrate file write or remote code execution; those outcomes are not claimed here.

## Evidence and impact

The source report records a POST to the login endpoint that returned HTTP 302, set a PHP session cookie, and redirected to `admin/`. A follow-up request using that session reached the protected panel and returned user-list content. The redacted [PoC](POC.md) retains the request and response structure without the third-party host, cookie value, or real user records. The report also lists ten black-box cases and at least ten additional distinct IPs found through asset search. Those identifiers and the associated screenshots are intentionally omitted.

An unauthenticated attacker may obtain a session for whichever account the altered query returns first. Depending on that account's role, this can expose protected financial and account data and permit changes to records. The documented case reached the administrator panel. The public [verification script](repro.py) accepts only one operator-supplied base URL, does not crawl for targets, does not fetch financial or user data, and does not print session cookies.

## Reproduction in an authorized test environment

1. Deploy the affected source snapshot with PHP 7 and MySQL, import the application's database, and create a test administrator account.
2. Send the request in [POC.md](POC.md) to the local `periksa_login.php` endpoint. The `#` character in the username must be URL-encoded as `%23`.
3. Observe a redirect to `admin/` or `manajemen/` and a session cookie when the query returns a privileged test account. Compare with an ordinary invalid login, which should return to the login page.

No third-party site is needed for reproduction. The script checks only the redirect and presence of a session cookie; it does not use that cookie to access protected content.

## Remediation

- Replace the login query with a prepared statement and bound parameters. Validate inputs consistently; escaping alone should not be the primary protection.
- After patching, rotate affected account passwords and review login and financial-change records for unauthorized activity.
- Use a dedicated, least-privilege MySQL account rather than the default `root` connection shown in the source repository.

## Disclosure note

The source report classified this issue as a 0Day on 2026-12-04 after checking public sources. This repository documents the login-handler SQL injection and its observed authentication bypass; it does not assert an assigned CVE or a demonstrated remote code execution path.

