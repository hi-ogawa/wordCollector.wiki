## Current archtecture on production

- Domain:
 - Registrar: [Muumuu Domain](https://muumuu-domain.com/)
   - `word-collector.xyz`
 - DNS server: [EntryDNS](https://entrydns.net/domains)
   - `word-collector.xyz (A) 52.69.132.73`
- EC2
 - Instance: `word collector`
 - Elastic IP: `52.69.132.73`
- S3: `hiogawa.wordcollector.production0`
- RDS(MySQL): `test`
- IAP: `hiogawa`

## Provisining