Both MSCHAPv1 and MSCHAPv2 are supported for clear-text passwords. If you're willing to use your AD infrastructure as a backend by utilizing the SAMBA/winbind functionality then ntlm_auth is required. You'll likely need to use both `mavis_tacplus-ng_ntlmauth.pl` and `mavis_tacplus-ng_ldap.pl` (the first one for actually authenticating users, and the second one for authorization).

Plus, remember to set `ms-chap backend = mavis`.

Sample configuration snippet:
```
    mavis module ntauth = external {
        setenv NT_DOMAIN = EXAMPLE
        exec = /usr/local/lib/mavis/mavis_tacplus-ng_ntlmauth.pl
    }

    mavis module = external-mt {
        setenv LDAP_BASE="dc=example,dc=local"
        setenv LDAP_USER="myuser@example.local"
        setenv LDAP_PASSWD="secret"
        setenv LDAP_HOSTS="ldap://127.0.0.1"
        exec = /usr/local/sbin/ldapmavis-mt
    }

    ms-chap backend = mavis
```
Actually, I don't have a suitable AD domain to test this, so this is not well tested and may or may not work for you.