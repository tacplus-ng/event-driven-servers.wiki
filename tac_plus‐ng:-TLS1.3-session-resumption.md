TLS1.3 session resumption is not implemented, for various reasons:
* resumption is _nice to have_, but not a must-have
* implementing it would be disproportionate to any benefit

Implementing it would require
* multi-process key sharing and key rotation
* remembering tickets for single-use
* remembering ticket context (certificate details, e.g.) over process boundaries

It looks more effective to just use TACACS+ single-connect with sane TCP session timeouts.