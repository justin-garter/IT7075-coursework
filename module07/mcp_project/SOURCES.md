# Sources

Knowledge base entries I added to `project_cve_kb.md`. Every CVE was checked against NVD or the vendor's own advisory. The host 10.0.0.30 and its banners are invented for this lab.

| KB section | CVE | Sources |
|---|---|---|
| nginx 1.18.0 | CVE-2021-23017 | nginx security advisory: https://mailman.nginx.org/pipermail/nginx-announce/2021/000300.html ; NVD: https://nvd.nist.gov/vuln/detail/CVE-2021-23017 |
| PostgreSQL 9.6 | CVE-2022-1552 | PostgreSQL advisory: https://www.postgresql.org/support/security/CVE-2022-1552/ ; versioning policy (9.6 end of life, 9.6.24 final): https://www.postgresql.org/support/versioning/ ; Debian security tracker (postgresql-9.6 unfixed): https://security-tracker.debian.org/tracker/CVE-2022-1552 |
| Microsoft Terminal Services | CVE-2019-0708 (BlueKeep) | NVD: https://nvd.nist.gov/vuln/detail/CVE-2019-0708 ; Microsoft MSRC: https://www.microsoft.com/en-us/msrc/blog/2019/05/prevent-a-worm-by-updating-remote-desktop-services-cve-2019-0708 ; CISA alert AA19-168A: https://us-cert.cisa.gov/ncas/alerts/AA19-168A |
| FlexNet Publisher 11.16 | CVE-2018-20033, CVE-2018-20031, CVE-2018-20032, CVE-2018-20034 | NVD: https://nvd.nist.gov/vuln/detail/CVE-2018-20033 ; Flexera: https://community.flexera.com/t5/FlexNet-Publisher-Knowledge-Base/CVE-2018-20033-remediated-in-FlexNet-Publisher/ta-p/94679 ; CISA ICS advisory ICSA-19-323-01: https://us-cert.cisa.gov/ics/advisories/icsa-19-323-01 |

SOLIDWORKS SolidNetWork License Manager runs FlexNet Publisher's lmgrd on port 25734 and its vendor daemon on 25735 by default: https://help.solidworks.com/2025/English/SolidWorks/Install_Guide/c_using_snl_licenses_w_firewalls.htm

The other sections of `project_cve_kb.md` came with the course. `project_cve_kb_course.md` is an unmodified copy of the course knowledge base, used as the "before" baseline.
