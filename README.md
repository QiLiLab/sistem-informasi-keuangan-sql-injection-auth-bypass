# SQL Injection Authentication Bypass in Sistem Informasi Keuangan

[中文报告](README.zh-CN.md) · [Redacted HTTP proof of concept](POC.md) · [Single-target verification script](repro.py)

**Discovery date:** 2026-12-04  
**Vendor:** Setiawan007  
**Product:** Sistem Informasi Keuangan  
**Weakness:** SQL injection in the login handler (CWE-89)  
**Status:** 0Day<br>
**Affected source snapshot:** `main` through commit [`6a4a62bb36d09bcdf044af5aa2fd1b367592a761`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/commit/6a4a62bb36d09bcdf044af5aa2fd1b367592a761)  
**Fixed release:** None identified in the source report

This publication copy omits third-party hostnames and IP addresses, session cookies, real user identities, financial records, and screenshots containing those details. The original DOCX, raw PoC, and bulk-scanning script are retained locally and are not part of this repository.

## Summary

Sistem Informasi Keuangan is an open-source PHP/MySQL application for recording income, expenses, bank accounts, receivables, payables, and financial reports. Its [`periksa_login.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/periksa_login.php) login handler inserts the submitted `username` directly into a SQL string. A crafted username can change the query predicate and bypass the password check without valid credentials.

When the query returns one or more rows, the handler fetches the first row and builds a session from that account's `user_id`, `user_username`, and `user_level`. It redirects to `admin/` for an `administrator` account or to `manajemen/` for a `manajemen` account. The documented deployment returned an administrator session.

## Affected versions and status

The affected source snapshot is commit `6a4a62bb36d09bcdf044af5aa2fd1b367592a761` (2026-12-03). The login handler was unchanged in the upstream `main` tree checked on 2026-12-07. No patched release was identified.

Deployment conditions: the application is running with PHP and MySQL, and its `periksa_login.php` endpoint is reachable. The endpoint may be in the web root or a subdirectory, depending on deployment.

## Root cause

The login handler performs the equivalent of:

```php
$username = $_POST['username'];
$password = md5($_POST['password']);
$login = mysqli_query($koneksi, "SELECT * FROM user WHERE user_username='$username' AND user_password='$password'");
```

The submitted username is not bound as a parameter or escaped before the query is executed. The code checks whether any rows were returned and then uses `mysqli_fetch_assoc($login)` to select the account for the session. Source: [`periksa_login.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/periksa_login.php).

The source repository's [`koneksi.php`](https://github.com/Setiawan007/Sistem-Informasi-Keuangan/blob/6a4a62bb36d09bcdf044af5aa2fd1b367592a761/koneksi.php) configures the default MySQL connection with the `root` account and an empty password.

## Evidence and impact

The documented POST to the login endpoint returned HTTP 302, set a PHP session cookie, and redirected to `admin/`. A follow-up request using that session reached the protected panel and returned user-list content. The redacted [PoC](POC.md) retains the request and response structure. The report also records ten black-box cases and at least ten additional distinct IPs found through asset search; their identifiers are withheld from this public copy.

An unauthenticated attacker can obtain a session for the account returned first by the altered query. That account's role determines access to protected financial and account data and the ability to change records. The documented case reached the administrator panel. The [verification script](repro.py) tests a single operator-supplied base URL.

## Reproduction in an authorized test environment

1. Deploy the affected source snapshot with PHP 7 and MySQL, import the application's database, and create a test administrator account.
2. Send the request in [POC.md](POC.md) to the local `periksa_login.php` endpoint. The `#` character in the username must be URL-encoded as `%23`.
3. Observe a redirect to `admin/` or `manajemen/` and a session cookie when the query returns a privileged test account. Compare with an ordinary invalid login, which should return to the login page.

The script checks the redirect and presence of a session cookie.

## Remediation

- Replace the login query with a prepared statement and bound parameters. Validate inputs consistently; escaping alone should not be the primary protection.
- After patching, rotate affected account passwords and review login and financial-change records for unauthorized activity.
- Use a dedicated, least-privilege MySQL account rather than the default `root` connection shown in the source repository.

