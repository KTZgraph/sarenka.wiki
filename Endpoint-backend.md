# Wyszukiwanie danych dla podatnosci o kodzie CVE-2010-3333
# http://127.0.0.1:8000/search/cve/CVE-2010-3333

HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

```json
{
    "cve": "CVE-2010-3333",
    "cvss_vector": "AV:N/AC:M/Au:N/C:C/I:C/A:C",
    "complexity": "medium",
    "authentication": "none",
    "vector": "network",
    "cvss": "9.3",
    "cwe": "CWE-119",
    "title": "RTF Stack Buffer Overflow Vulnerability",
    "availability": "COMPLETE",
    "confidentiality": "COMPLETE",
    "products": [
        {
            "vendor": "microsoft",
            "name": "office",
            "version": "2003",
            "system": "sp3"
        },
        {
            "vendor": "microsoft",
            "name": "office",
            "version": "2004",
            "system": "*"
        },
        {
            "vendor": "microsoft",
            "name": "office",
            "version": "2007",
            "system": "sp2"
        },
        {
            "vendor": "microsoft",
            "name": "office",
            "version": "2008",
            "system": "*"
        },
        {
            "vendor": "microsoft",
            "name": "office",
            "version": "2010",
            "system": "*"
        },
        {
            "vendor": "microsoft",
            "name": "office",
            "version": "2011",
            "system": "*"
        },
        {
            "vendor": "microsoft",
            "name": "office",
            "version": "xp",
            "system": "sp3"
        },
        {
            "vendor": "microsoft",
            "name": "open_xml_file_format_converter",
            "version": "*",
            "system": "*"
        }
    ]
}
```