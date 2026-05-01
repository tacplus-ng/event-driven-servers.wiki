_This is work in progress, feel free to contribute at https://github.com/MarcJHuber/event-driven-servers/discussions/182 to improve this article._

TLS/DTLS
- Use TLS/DTLS wherever possible. tac_plus-ng support certificate based authentication, but also TLS pre-shared keys
- TLS only provides authentication. Use a (possibly and most likely custom) MAVIS backend for certificate-based host details

Pre-shared keys
- Don't reuse RADIUS shared secrets or TACACS+ keys.

Passwords
- Don't reuse passwords, especially not the clear-text ones (CHAP/MSCHAPv1/MSCHAPv2)

MAVIS modules
- In case of the LDAP backends, consider setting the LDAP_MEMBEROF_REGEX and LDAP_MEMBEROF_FILTER environment variables. Also, the LDAP_NESTED_MEMBEROF_DEPTH variable can be used to speed up searches by limiting the search depth.
- The "groups" MAVIS module can filter groups too, but early filtering is preferable.

Role-based access control
- Think about your use cases, and implement matching profiles.
- Use the external back-ends (I'd suggest the AD/LDAP ones) for user authentications and group/membership assignment.
- Map group memberships to profiles.
- Consider using tags. See the database demo configurations for details.

Logging
- Logging to syslog will give you better performance than logging to files.
- The logging format isn't static, you can (and probably should) customize it.

Scaling
- You're likely to overestimate the number of concurrent TACACS+ connections required. Remember that actual connections are only required if someone is actually logged in. What's the size of your user base? How many devices will a user access, concurrently?
