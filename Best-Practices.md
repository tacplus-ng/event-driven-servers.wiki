_This is work in progress, feel free to contribute at https://github.com/MarcJHuber/event-driven-servers/discussions/182 to improve this article._

TLS/DTLS
- Use TLS/DTLS wherever possible. tac_plus-ng support certificate based authentication, but also TLS pre-shared keys
- TLS only provides authentication. Use a (possibly and most likely custom) MAVIS backend for certificate validation.

Pre-shared keys
- Don't re-use RADIUS shared secrets or TACACS+ keys.

MAVIS modules
- In case of the LDAP backends, consider setting the LDAP_MEMBEROF_REGEX and LDAP_MEMBEROF_FILTER environment variables.

Passwords
- Don't reuse passwords, especially not the clear-text ones (CHAP/MSCHAPv1/MSCHAPv2)
