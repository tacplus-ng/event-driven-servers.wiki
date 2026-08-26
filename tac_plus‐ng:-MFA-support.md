Push-based _Multi-factor authentication_ is supported for all **tac_plus-ng** authentication methods (both TACACS+ and RADIUS). Also, TACACS+ authorization support is implemented.

MFA requires a suitable **MAVIS** backend to be configured. The distribution comes with at trivial MFA mock-up **MAVIS** module to demonstrate MFA functionality: [mavis_tacplus-ng-demo-mfa.pl](https://raw.githubusercontent.com/MarcJHuber/event-driven-servers/refs/heads/master/mavis/perl/mavis_tacplus-ng-demo-mfa.pl). In production, a multi-threaded **MAVIS** backend (suggestion: `radmavis-mt`) should be used.
### Authentication
MFA for authentication can be enabled on a per-user basis, like

```
user ... {
    ...
    mfa = yes # or 'no', or 'mfa acl = ...'
    ...
}
```
or at realm level:
```
mfa = yes # or 'no', or 'mfa acl = ...'
```
Also, this can be part of a `TACPROFILE` set by **MAVIS**.

### Authorization
If you want to use MFA for authorization, you can so by enabling it in profile script context. For example, for SHELL authorization:

```
profile demo {
    script {
        if (service == shell) {
            if (cmd == "") {
                set priv-lvl = 15
                mfa = yes # or 'no', or 'mfa acl = ...'
            }
            permit
        }
    }
}
```
This can for example be used if you want to force MFA on users not authenticated via TACACS+ but locally on the device.

