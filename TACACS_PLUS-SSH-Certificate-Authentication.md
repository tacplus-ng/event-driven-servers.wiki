First and foremost: No, SSH Certificate Authentication is currently not an option.

A possible way to implement this would be based on implementing [RfC 7055: A GSS-API Mechanism for the Extensible Authentication Protocol](https://www.rfc-editor.org/rfc/rfc7055.html) for SSH, where SSHD would forward the SSH EAP packets to an EAP-capable TACACS+ server.

That's basically pretty similar to
[RADIUS Extension for Certificate-based SSH Authentication](https://www.ietf.org/archive/id/draft-vishwakarma-opsawg-ssh-cert-radius-02.html), please have a look at the [OPSAWG mail archive](https://mailarchive.ietf.org/arch/browse/opsawg/?so=subject&q=vishwakarma) for discussion details.

Quite a lot of that code actually exists: [Moonshot](https://www.jiscmail.ac.uk/cgi-bin/webadmin?A3=ind1105&L=MOONSHOT-COMMUNITY&E=base64&P=42244&B=--Apple-Mail-9-731528599&T=application%2Fpdf;%20name=%22MoonshotTerena2011.pdf%22&N=MoonshotTerena2011.pdf) provides a GSS-API implementation, and moving that on to TACACS+ looks viable.
