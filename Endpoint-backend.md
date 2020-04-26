# Wyszukiwanie danych dla podatnosci o kodzie CVE-2010-3333
# http://127.0.0.1:8000/search/cve/CVE-2010-3333

GET /search/cve/CVE-2010-3333
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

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
    "products": "[<connectors.cve_search.product.Product object at 0x000001EE9A548F48>, <connectors.cve_search.product.Product object at 0x000001EE9A548888>, <connectors.cve_search.product.Product object at 0x000001EE9A548E88>, <connectors.cve_search.product.Product object at 0x000001EE9A548EC8>, <connectors.cve_search.product.Product object at 0x000001EE9A548448>, <connectors.cve_search.product.Product object at 0x000001EE9A548948>, <connectors.cve_search.product.Product object at 0x000001EE9A548648>, <connectors.cve_search.product.Product object at 0x000001EE9A548688>]"
}