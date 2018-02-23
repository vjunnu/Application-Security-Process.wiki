Welcome to the Application-Security-Process wiki!
# Purpose
This process intends to provide a suggested framework for an application security team to streamline the application assessments of web, mobile, api for your organization. However, the lead analyst for a given assessment should apply expert judgement in determining the most effective techniques and approaches that can be used to ensure efficient completion of that assessment. OWASP Top 10 will be the primary focus of the internal assessment. **This process does not document a methodology to perform security assessment but an approach. **

# Risk rating the application

In order order to prioritize the applications, the application needs to be risk rated based on the data sensitivity, confidentiality, availability, etc. A risk scoring model should be used to classify these applications.Each question below has been assigned a score. If answered as yes, the final score will help determining the risk of the asset based on the given legend. 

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

```Hint```: A spreadsheet can be used to make the scoring part easy. 

# Frequency 

Once the applications have been risk rated as High, Medium and Low. An assessment frequency should be set. This helps in prioritizing the applications. 

*  `High risk asset`: Depending the volume of the application it could be set to every quarter/6 months
*  `Medium risk asset`: Depending the volume of the application it could be set to every 6 months/annually
*  `Low risk asset`:Depending the volume of the application it could be set to every annually/biannually

# Assessment Notification:
* Inform the respective stakeholder of the assessment
* Include testing window
* Testing environment
* The communication should elaborate the impact of the assessment such as data could be modified, downtime, etc. 
 

# Vulnerability Risk Rating

https://www.owasp.org/index.php/OWASP_Risk_Rating_Methodology
https://www.first.org/cvss/calculator/3.0 


# Remediation timelines
A timeline needs to be defined for the identified security finding

Severity
* `**Critical**`: Immediately or 5 days
* `**High**`: upto 30 days
* `**Medium**`: up to 60 days
* `**Low**`: upto business discretion





