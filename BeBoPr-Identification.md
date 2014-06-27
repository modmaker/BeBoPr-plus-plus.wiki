# Board Versions and Identification

All BeBoPr boards have a rectangular area on the PCB that identifies the board version (name) and revision like shown below.

![BeBoPr++ board ID](http://imagizer.imageshack.us/v2/150x100q90/823/7k6f.jpg)

The BeBoPr++ R1 and later have the identification on the bottom side, all preceding version have it on the top side.

The identification starts with the board name, either BEBOPR or BEBOPR++. The next field is the board revision number, r3 for revision three. The four digit field is a unique identifier for the board's PCB design.

The following board versions can be found in the field: (in reverse chronological order)

## BeBoPr++ Boards

| Name | Revision | Identifier | Description |
|:----:|:--------:|:----------:|:-----------:|
| BEBOPR++ | r3 | 4051 | production version of the BeBoPr++ board using a PCB with black solder mask|
| BEBOPR++ | r2 | 4021 | pre-production version of the BeBoPr++ board |
| BEBOPR++ | r1 | 3501 | pre-production version of the BeBoPr++ board |

## BeBoPr+ Boards

The BeBoPr-plus exists of a revision 2 BeBoPr with a (non-removable) R1 Bridge attached to the board.

| Name | Revision | Identifier | Description |
|:----:|:--------:|:----------:|:-----------:|
| BEBOPR | r2 | 2191 | production version of the BeBoPr, also used for the BeBoPr+ |


## BeBoPr Boards with Bridge

To make the BeBoPr compatible with the BeagleBone Black, the [Bridge](https://github.com/modmaker/BeBoPr/wiki/BeBoPr-Bridge) was created and released as open source hardware. The Bridge is a (removable) adapter that is stacked between the BeagleBone and the BeBopr. Two versions of the Bridge exist, R0 and R1. The R1 revision has a change in the wiring of the enable signals. This only affects operation with 5 axes.

| Name | Revision | Identifier | Description |
|:----:|:--------:|:----------:|:-----------:|
| BEBOPR | r3 | 3021 | Version of the BeBoPr produced by circuitco. This is the r2 version with integrated patches (stepper enable pull-ups and jumper J21)|
| BEBOPR | r2 | 2191 | production version of the BeBoPr, also used for the BeBoPr+|


## BeBoPr Boards

The original BeBoPr boards were designed for the original BeagleBone (a.k.a. BeagleBone White). These boards can only be used with a BeagleBone Black after [disabling the eMMC and HDMI peripherals](https://github.com/modmaker/BeBoPr/wiki/BeBoPr-goes-Black).

| Name | Revision | Identifier | Description |
|:----:|:--------:|:----------:|:-----------:|
| BEBOPR | r3 | 3021 | Version of the BeBoPr produced by circuitco. This is the r2 version with integrated patches (stepper enable pull-ups and jumper J21)|
| BEBOPR | r2 | 2191 | Production version of the BeBoPr, also used for the BeBoPr+ |
| BEBOPR | r1 | 2131 | First version of the BeBoPr, with added Pololu stepper driver sockets |
| BEBOPR | r0 | 2101 | The very first BeBoPr, smaller than the later boards and without stepper driver sockets |

