*This page is work in progress. Not all configurations have actually been tested yet. Please notify the author of any inconsistencies or errors found.*

# Compatibility

The PEPPER can be as driver module with BeBoPr boards, or as general purpose step/dir signal driven board for 3rd party hardware.
  
If you're not sure what board version you have: [Here's how to identify it by the markings on the board](BeBoPr-Identification).

### BeBoPr++

For the PEPPER board to function with a BeBoPr++ board, **close jumper JP4 on the BeBoPr++** and **keep jumper JP3 open**. This provides 5 Volt power to the PEPPER for the on-board logic. See the section named "Jumpers" in the BeBoPr++ User Manual.

### BeBoPr+

For the PEPPER board to function with a BeBoPr+ board, no action is needed. Just **make sure that J21 is still closed** (this was the default at time of shipment).

### BeBoPr (any)

If your board has a **jumper J21** located between connector J5 and DIP switch SW5, make sure that this jumper is **closed** (shorted) by a piece of wire. This was the default situation at time of shipment, but the jumper wire may have been cut or removed since then.

### 3rd Party Boards

To function with non BeBoPr hardware, connect the signals as indicated in the table for [J1, the interface connector](PEPPER-Signals#J1). Use 5 Volt or 3.3 Volt level signals. The #IO_ENABLE signal should be an open collector or open drain type signal to prevent feeding the 3.3 Volt supply from a 5 Volt high output.

