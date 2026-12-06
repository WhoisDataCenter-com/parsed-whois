# Free Parsed WHOIS API

Get clean and structured WHOIS data for any domain name with the WhoisDataCenter Parsed WHOIS API.

The API converts WHOIS data into easy-to-use fields such as registration dates, registrar details, registrant information, administrative contacts, technical contacts, nameservers, and domain status.

## Endpoint

```http
GET https://api.whoisdatacenter.com/v4/domain/whois/parsed
```

## Parameters

| Parameter | Required | Description |
|---|---|---|
| domain | Yes | Domain name to look up, such as `marketxy.com` |
| format | No | Response format: `json`, `xml`, or `csv`. Default is `json` |

## Example Request

```bash
curl -X GET "https://api.whoisdatacenter.com/v4/domain/whois/parsed?domain=marketxy.com" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/json"
```

## Get Your Free API Key

Create your free WhoisDataCenter account and get your API key:

https://app.whoisdatacenter.com/sign-up

## Authentication

Use your API key as a Bearer token:

```text
Authorization: Bearer YOUR_API_KEY
```

Never publish your real API key on GitHub or in public code.

## Example API URL

```text
https://api.whoisdatacenter.com/v4/domain/whois/parsed?domain=marketxy.com
```

## Response Formats

The API supports:

- JSON
- XML
- CSV

JSON is used by default.

### JSON

```text
https://api.whoisdatacenter.com/v4/domain/whois/parsed?domain=marketxy.com
```

### XML

```text
https://api.whoisdatacenter.com/v4/domain/whois/parsed?domain=marketxy.com&format=xml
```

### CSV

```text
https://api.whoisdatacenter.com/v4/domain/whois/parsed?domain=marketxy.com&format=csv
```

## Example JSON Response

```json
{
  "execution_time_ms": 2076,
  "status": true,
  "data": {
    "domain_name": "marketxy.com",
    "query_time": "2026-05-12 11:27:03",
    "dates": {
      "create_date": "2024-10-09",
      "update_date": "2025-07-12",
      "expiry_date": "2034-10-09"
    },
    "registrar": {
      "id": "1068",
      "name": "NAMECHEAP INC",
      "url": "http://www.namecheap.com",
      "whois_server": "whois.namecheap.com"
    },
    "registrant": {
      "name": "Redacted for Privacy",
      "company": "Privacy service provided by Withheld for Privacy ehf",
      "email": "226954c46487463d9eee2ab909daafd5.protect@withheldforprivacy.com",
      "phone": "+354.4212434",
      "fax": "",
      "address": "Kalkofnsvegur 2",
      "city": "Reykjavik",
      "state": "Capital Region",
      "zip": "101",
      "country": "IS"
    },
    "administrative": {
      "name": "Redacted for Privacy",
      "company": "Privacy service provided by Withheld for Privacy ehf",
      "email": "226954c46487463d9eee2ab909daafd5.protect@withheldforprivacy.com",
      "phone": "+354.4212434",
      "fax": "",
      "address": "Kalkofnsvegur 2",
      "city": "Reykjavik",
      "state": "Capital Region",
      "zip": "101",
      "country": "IS"
    },
    "billing": {
      "name": "",
      "company": "",
      "email": "",
      "phone": "",
      "fax": "",
      "address": "",
      "city": "",
      "state": "",
      "zip": "",
      "country": ""
    },
    "technical": {
      "name": "Redacted for Privacy",
      "company": "Privacy service provided by Withheld for Privacy ehf",
      "email": "226954c46487463d9eee2ab909daafd5.protect@withheldforprivacy.com",
      "phone": "+354.4212434",
      "fax": "",
      "address": "Kalkofnsvegur 2",
      "city": "Reykjavik",
      "state": "Capital Region",
      "zip": "101",
      "country": "IS"
    },
    "nameservers": [
      "cass.ns.cloudflare.com",
      "gerald.ns.cloudflare.com"
    ],
    "statuses": [
      "clientTransferProhibited https://icann.org/epp#clientTransferProhibited"
    ]
  }
}
```

## Response Structure

| Field | Description |
|---|---|
| execution_time_ms | API execution time in milliseconds |
| status | Shows whether the request was successful |
| data | Main parsed WHOIS response |
| domain_name | Domain name |
| query_time | Time when the WHOIS record was collected |
| dates | Domain creation, update, and expiry dates |
| registrar | Registrar ID, name, URL, and WHOIS server |
| registrant | Registrant contact details |
| administrative | Administrative contact details |
| billing | Billing contact details |
| technical | Technical contact details |
| nameservers | List of domain nameservers |
| statuses | List of domain status values |

## Why Use Parsed WHOIS?

Parsed WHOIS is easier for developers because the response is grouped into clear sections.

For example:

```json
"dates": {
  "create_date": "2024-10-09",
  "update_date": "2025-07-12",
  "expiry_date": "2034-10-09"
}
```

Registrar information is also grouped together:

```json
"registrar": {
  "id": "1068",
  "name": "NAMECHEAP INC",
  "url": "http://www.namecheap.com",
  "whois_server": "whois.namecheap.com"
}
```

Nameservers are returned as a simple array:

```json
"nameservers": [
  "cass.ns.cloudflare.com",
  "gerald.ns.cloudflare.com"
]
```

## Use Cases

The Parsed WHOIS API can be used for:

- Cybersecurity
- Threat intelligence
- OSINT research
- Domain research
- Brand protection
- Fraud detection
- Due diligence
- Domain monitoring
- Registrar research
- Domain portfolio management
- Building dashboards
- Data analysis

## Credits

Each Parsed WHOIS lookup uses 1 API credit.

## For Support

https://whoisdatacenter.com/contact-us/

## Official Documentation

https://whoisdatacenter.com/api-docs/#parsed-whois

## About WhoisDataCenter

WhoisDataCenter provides Live WHOIS Lookup, Historical WHOIS, WHOIS Timeline, Parsed WHOIS, Raw WHOIS, Reverse WHOIS, newly registered domain feeds, updated domain feeds, expired domains, expiring domains, dropped domains, and other domain intelligence APIs.

Website: https://whoisdatacenter.com
