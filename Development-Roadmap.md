In the short term, the development roadmap has two main branches:
* CLI implementation of reversible, Lightning channels on SegNet
* Multi-hop routing, including channel discovery, fees, and failure recovery

We want to make the two branches modular and independent to the extent possible without increasing the final complexity.  The multi-hop routing is built upon the single channel implementation.  There can also be multiple types of routing methods used, but they all will use the same 1-hop channel code.

Single-Lightning channel code next steps:

- [x] implement new sighash types for segwit (mostly)
- [x] spend from p2wpkh outputs in the uspv wallet
- [ ] add feature flag bits and error handling to LNDC negotiation
- [ ] get op_csv into segnet (failing that, make a different segnetCSV, but avoid if at all possible)
- [ ] integrate channel state serialization into uspv db
- [ ] negotiate fund tx over LNDC, broadcast to segnet and store on disk
- [ ] update channel state over LNDC, with elkrem in db
- [ ] monitoring for un-cooperative channel close and invalid close (no outsourcing in LND yet, can be a separate executable)
- [ ] negotiate cooperative channel close, broadcast to segnet, and update db
- [ ] user specified un-cooperative close, broadcast to segnet, track op_csv output in wallet db (auto-sweep?)

That should be it for single channel.  No problem right :)



