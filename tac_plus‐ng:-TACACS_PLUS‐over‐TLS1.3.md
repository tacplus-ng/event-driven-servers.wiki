**tac_plus-ng** supports TACACS+ over a TLS1.3-secured tunnel. Interoperability was successfully tested with Cisco's IOS-XE 17.15.4 and 17.18.1a.

Sample **tac_plus-ng** configuration: https://github.com/MarcJHuber/event-driven-servers/blob/master/tac_plus-ng/sample/tac_plus-ng-tls.cfg

Sample certificate authority and IOX-XE configuration hints: https://github.com/MarcJHuber/event-driven-servers/blob/master/tac_plus-ng/sample/democa/

TLS1.3 with pre-shared keys is supported, but I'm not aware of any third-party implementations, so you're stuck with the still experimental [tactester](https://github.com/MarcJHuber/event-driven-servers/blob/master/tactester). Setting TLS1.3 PSKs via MAVIS also works.

### TLS1.3 session resumption
TLS1.3 session resumption is not implemented, for various reasons:
* resumption is _nice to have_, but not a must-have
* implementing it would be disproportionate to any benefit

Implementing it would require
* multi-process key sharing and key rotation
* remembering tickets for single-use
* remembering ticket context (certificate details, e.g.) over process boundaries

It looks more effective to just use TACACS+ single-connect with sane TCP session timeouts.