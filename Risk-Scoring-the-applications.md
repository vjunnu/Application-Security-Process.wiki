In order order to prioritize the applications, the applications needs to be risk rated based on the data sensitivity, confidentiality, availability, etc. A risk scoring model should be used in classify these applications.

**Scoring Model:**
**Legend:**
`High`: 15 to 25
`Medium`: 9 to 14
`Low`: 0 to 8

1. Is the asset public facing? `2`
1. Is the asset Internal facing? `1`
1. Does it handle confidential information PII (SSN, ITIN, DL, Passport #, Client Account #, Business)`3`
1. Does it handle credit card data?`3`
1. Does it expose any business strategies, risk, and vulnerabilities?`2`
1. Does it handle First name, last name, phone, email address?`1`
1. Does it handle Public data (ads & press release)?`1`
1. Does it need to adhere to any Compliance (PCI, SOX, and ISO)?`If yes 2 otherwise 1`
1. Will it impact the business in case of loss of availability?`3`
1. Will it impact business in case of loss of availability?`3`
1. Will it impact employees in case of loss of availability?`1`
1. Does it require Form Based, HTTP/HTTPS or OAuth type of authentication?`2`
1. Does it require AD, SAML type of authentication`1`






