Sci-Fi One-Button Terminal

Display On/Off State

```
// ****************************
//
// Sci-Fi One-Button Terminal
// Screen size: 256x192
//
// ****************************

// =============================
//
// Variables
//
// =============================
$font:DEBUG
$fontsize:1.2
$fontcolor:255,255,255
$fontheader:0,88,151

$bgcolor:0,0,0
$bordercolor:0,88,151

# Define the block/group that you want to check
$blockname:Refinery Test
$isgroup:false

# Define a short description. Only a single line
$description:Switch On/Off
$descriptioncolor:53,172,169

# Setup the on/off state
$texton:On
$coloron:56,126,86
$textoff:Off
$coloroff:209,87,46
$greycolor:45,53,53

// =============================
//
// Begin Display Config
//
// =============================
display:0
font:$(font):$(fontsize):$(fontcolor)
bgcolor:$(bgcolor)

# === Header ===
graphic:icon
size:248,50:a
position:128,30:a
icon:VIS_Icon_Border
color:$(bordercolor)
thickness:4:a

graphic:text:value
size:246,48:a
position:128,30:a
alignment:center
check:onoff:$(blockname):$(isgroup)
text:%blockname%
color:$(fontheader)

# === Description ===
graphic:text
position:128,96:a
alignment:center
text:$(description)
color:$(descriptioncolor)

# === On / Off State ===
graphic:text:on
position:118,157:a
check:onoff:$(blockname):$(isgroup)
alignment:right
text:$(texton)
gradient:0.0:$(greycolor)
gradient:1.0:$(coloron)

graphic:text
position:128,157:a
text:/
alignment:center

graphic:text:off
position:138,157:a
check:onoff:$(blockname):$(isgroup)
alignment:left
text:$(textoff)
gradient:0.0:$(greycolor)
gradient:1.0:$(coloroff)
```