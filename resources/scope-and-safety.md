# Scope, authorisation, and safe testing rules

## Authorised target

This project is designed around one deliberately vulnerable application that the student runs locally:

`http://192.168.56.102/dvwa/`

The target runs on a Metasploitable2 virtual machine in VirtualBox, reachable from the Kali Linux attacking machine via a host-only network adapter.

## Not authorised

- Public websites or internet-facing applications.
- School, employer, client, or government systems.
- Other students' devices or accounts.
- Credential theft, password collection, persistence, destructive actions, or denial-of-service testing.
- Sending phishing messages or collecting real personal information.

## Safe evidence

Use fictional accounts and harmless proof-of-concept demonstrations. Redact any accidental secrets. Keep findings reproducible and limited to the authorised local lab environment described above.