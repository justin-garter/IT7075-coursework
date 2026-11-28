# vsftpd 2.3.4
The vsftpd 2.3.4 FTP server (commonly seen on port 21) shipped with a malicious backdoor introduced into the source distribution. Connecting with a username ending in ":)" opens a command shell on TCP port 6200, granting remote command execution as root. Tracked as CVE-2011-2523. Severity: critical. Remediation: upgrade to a clean, vendor-verified vsftpd build and verify package checksums; never run software from unverified mirrors.

# OpenSSH 7.2p2
OpenSSH versions before 7.7 (including the 7.2 series often seen on port 22) are affected by a username enumeration weakness, CVE-2018-15473. By measuring response timing differences to malformed authentication requests, an attacker can determine which usernames exist on the system, aiding password-guessing and spear-phishing. Severity: medium. Remediation: upgrade OpenSSH to 7.7 or later, enforce key-based authentication, and rate-limit authentication attempts with fail2ban.

# Apache httpd 2.4.49
Apache HTTP Server 2.4.49 (port 80/443) contains a path-traversal flaw, CVE-2021-41773. A crafted URL using encoded "../" sequences can read files outside the document root, and when mod_cgi is enabled it escalates to remote code execution. Severity: critical. Remediation: upgrade to Apache 2.4.51 or later, disable directory aliasing you do not need, and ensure "require all denied" is set on the filesystem root.

# Apache Log4j 2.14
Applications using Apache Log4j 2 versions 2.0-beta9 through 2.14.1 are vulnerable to Log4Shell, CVE-2021-44228. If attacker-controlled text is logged, a JNDI lookup string such as "${jndi:ldap://...}" causes the server to fetch and execute remote code. This often surfaces through web services on ports 80/443/8080. Severity: critical. Remediation: upgrade Log4j to 2.17.1 or later, set log4j2.formatMsgNoLookups=true as a stopgap, and block outbound LDAP/RMI from servers.

# Samba 3.5.0
Samba file-sharing services (ports 139/445) from 3.5.0 up to 4.6.4 are vulnerable to CVE-2017-7494, nicknamed SambaCry. An authenticated client that can write to a share can upload and trigger a shared library, achieving remote code execution on the server. Severity: critical. Remediation: patch Samba to a fixed release, add "nt pipe support = no" to smb.conf as mitigation, and restrict share write access.

# Microsoft SMBv1
Windows hosts exposing SMBv1 (port 445) are vulnerable to EternalBlue, CVE-2017-0144, addressed by bulletin MS17-010. A malformed SMBv1 packet causes a buffer overflow leading to remote code execution; this was the propagation vector for the WannaCry and NotPetya worms. Severity: critical. Remediation: apply MS17-010, disable SMBv1 entirely, and block port 445 at the network perimeter.

# ProFTPD 1.3.5
ProFTPD 1.3.5 (port 21) with the mod_copy module enabled is vulnerable to CVE-2015-3306. The SITE CPFR and SITE CPTO commands can be used without authentication to copy files anywhere the daemon can write, enabling attackers to plant a web shell or read sensitive files. Severity: high. Remediation: upgrade ProFTPD, disable mod_copy unless required, and run the FTP daemon under a restricted account.

# OpenSSL 1.0.1
Services using OpenSSL 1.0.1 through 1.0.1f for TLS (ports 443, 993, 995, and others) are vulnerable to Heartbleed, CVE-2014-0160. A malformed TLS heartbeat request makes the server return up to 64 KB of process memory per request, which can leak private keys, session cookies, and credentials. Severity: critical. Remediation: upgrade OpenSSL to 1.0.1g or later, revoke and reissue affected certificates and keys, and force user password resets.

# MySQL 5.5
MySQL and MariaDB database servers (port 3306) in several 5.5/5.6 builds are affected by CVE-2012-2122, an authentication-bypass flaw. On vulnerable systems a timing issue lets a repeated login with an incorrect password occasionally succeed, granting access without valid credentials. Severity: high. Remediation: patch the database, never expose 3306 to untrusted networks, and require TLS plus strong, unique account passwords.

# Redis 4.0
Redis instances (port 6379) left without authentication and reachable over the network can be abused for remote code execution. An attacker writes a malicious module or crafted RDB/SSH key file via unauthenticated commands and loads it. There is no single CVE; this is a configuration weakness widely exploited in the wild. Severity: critical. Remediation: require a strong "requirepass", bind Redis to localhost or a private interface, enable protected-mode, and disable the MODULE and CONFIG commands.

# PHP-CGI
Web servers running php-cgi (ports 80/443) are vulnerable to CVE-2012-1823, an argument-injection flaw. Query strings beginning with "?-" are passed to the PHP binary as command-line switches, allowing source disclosure or remote code execution. Severity: critical. Remediation: upgrade PHP, use PHP-FPM instead of php-cgi, and add a web-server rule that rejects request strings starting with a dash.

# Telnet service
A telnet service (port 23) transmits all data, including usernames and passwords, in cleartext with no encryption. Anyone able to observe the traffic can capture credentials, and telnet is frequently left enabled with default credentials on routers, switches, and IoT devices. Severity: high. Remediation: disable telnet entirely and replace it with SSH; if a serial-console fallback is required, isolate it on a dedicated management network.

# nginx 1.18.0
nginx 0.6.18 through 1.20.0 (ports 80/443), including 1.18.0, has an off-by-one error in its DNS resolver, CVE-2021-23017. When the "resolver" directive is configured, an attacker who can forge DNS responses can cause a 1-byte memory overwrite that crashes a worker process and may allow code execution. Severity: high. Remediation: upgrade to nginx 1.20.1 or 1.21.0 or later, and remove the resolver directive where it is not needed.

# PostgreSQL 9.6
PostgreSQL 9.6 (port 5432) reached end of life on November 11, 2021. Version 9.6.24 was its final release, so it receives no further security fixes. Later flaws were fixed only in supported branches, for example CVE-2022-1552, where autovacuum, REINDEX and other maintenance commands skip the "security restricted operation" sandbox, letting a user who can create objects run SQL functions as the superuser who maintains them. The PostgreSQL project fixed it in 10.21 and later and does not test unsupported versions, and Debian's security tracker lists its postgresql-9.6 package as unfixed. Severity: high. Remediation: upgrade to a supported major version and never expose port 5432 to untrusted networks.

# Microsoft Terminal Services
Remote Desktop Services, formerly Terminal Services (port 3389), is a frequent entry point for ransomware and password-guessing attacks. Unpatched Windows 7, Windows Server 2008 R2 and earlier are vulnerable to BlueKeep, CVE-2019-0708, a wormable remote code execution flaw that needs no authentication; Windows 8 and later are not affected by it. Severity: critical on legacy Windows. Remediation: apply the May 2019 Microsoft updates, enable Network Level Authentication, and allow 3389 only from a management network or VPN with MFA.

# FlexNet Publisher 11.16
FlexNet Publisher license servers, including the SOLIDWORKS SolidNetWork License Manager (lmgrd on port 25734, vendor daemon on 25735 by default), are affected in versions 11.16.1.0 and earlier by CVE-2018-20033, a remote code execution flaw in lmgrd and the vendor daemon, and by the denial-of-service flaws CVE-2018-20031, CVE-2018-20032 and CVE-2018-20034. Severity: critical. Remediation: upgrade lmgrd and the vendor daemon to FlexNet Publisher 11.16.2 (2018 R4) or later by installing a current SolidNetWork License Manager, and allow 25734/25735 only from the engineering subnet.
