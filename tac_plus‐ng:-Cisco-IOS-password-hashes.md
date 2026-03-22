tac_plus-ng supports IOS type 4, 5, 7, 8 and 9 passwords:

```
    user demo {
        password login = 9 "$9$liow0/EeriQ6a447fRH.4Od51j33kLVHw/05iiQHREc"
    #   password login = 8 "$8$haaFBCXUHOY5t20ZnyLZVfgKq9N/cMZ/kUENQKhZJtg"
    #   password login = 7 "2812060C59" # this is not a hash, just obfuscated
    #   password login = 5 "$1$1234567$TLRE/9Pbm.rlHH7HjBasw0"
    #   password login = 4 "8dRFP1J9O6GAqxXpGW7e0ZKm5h2ssUShP3mvb.0eKic"
    }
```
Check out [tac_plus-ng: Password encryption](https://github.com/MarcJHuber/event-driven-servers/wiki/tac_plus%E2%80%90ng:-Password-encryption) for details on type 6 support.

