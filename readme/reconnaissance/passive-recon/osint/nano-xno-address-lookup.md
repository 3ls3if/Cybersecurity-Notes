---
icon: coins
---

# Nano (XNO) Address Lookup

Nano addresses start with `nano_` (older ones with `xrb_`) followed by 60 characters, e.g. `nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3`.

## Resources

* [https://nanexplorer.com/](https://nanexplorer.com/) - account balance, history and blocks (`https://nanexplorer.com/nano/accounts/<address>`)
* [https://docs.nano.org/commands/rpc-protocol/](https://docs.nano.org/commands/rpc-protocol/) - public node RPC, no key needed:

```
curl -s https://node.somenano.com/proxy -d '{"action":"account_info","account":"nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3"}'
curl -s https://node.somenano.com/proxy -d '{"action":"account_history","account":"nano_3t6k35gi95xu6tergt6p69ck76ogmitsa8mnijtpxm9fkcm736xtoncuohr3","count":"10"}'
```
