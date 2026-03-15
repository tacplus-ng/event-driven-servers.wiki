In case you want to limit the number of connections a client can establish: `tac_plus-ng` won't help you with that. However, your OS might. E.g., on Linux,

```
iptables -A INPUT -p tcp --syn --dport <PORT> -m connlimit --connlimit-above <LIMIT> -j REJECT
```