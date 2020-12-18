Welcome to the TVHeadend-For-RPI-and-HDStar-Sat-Receiver-DVB-S2 wiki!

# Background
I had a version or Librelec 8.x running on Rasberry Pi 3 with Crazy Cats drivers and the HD Star Satellite USB receiver for FreeSat and a Gianatech DVB-T2 USB for Freeview HD. This was fine providing a reliable SAT/Terrestrial mix of free to air UK channels. All worked fine.

The Giantech DVB-T2 has been reliable and produces great quality video as does the HD Star. Both are low-cost units, £20 and £35 respectively in 2018. Used with RP3 and Librelec 

## LibreElec
The updates to LibreElec started to break the setup I had not an issue as I just kept the old version and did not upgrade. 9.x worked fine as a client so I kept the server (TVHeadend) on the old 8.x with Crazy cat drivers no changes. Again all fine.

## 2020 November
Suddenly the RP4 client running LibreElec 9.3 (Latest Leia) started to have issues.

* Video had dropped frames, lip-synch issues, stability (the server would lock up and crash (Librelec 8.x running on Rasberry Pi 3 with Crazy Cats drivers and the HD Star Satellite USB receiver for FreeSat)
* As nothing had changed I thought it might be a local networking issue so I direct cabled the units, still not change. I tried an Intel PC running Windows 10 and the dropped frames went away but still, the server issues remained.

A friend of mine had EXACTLY the same setup and he reported the SAME problem!

* So no software had changed and the hardware was the same.
* The only shared component was the satellite! (Astra)

## 2020 December
After speaking to the LibreElec folk they said no ALL THE DRIVERS in Librelect work fine no issues. No issues in TVheadend either.
So what was the problem?

# Root Cause
There were several issues that conspired to surface this odd behaviour

1. The TRIGGER EVENT in 2020 November was the migration of the EPG (Electronic Program Guide) from one transponder to another.
1. This surfaced a previously submarined bug in TVHeadend related to threading in EPG processing.
1. The result was the server instability on a system with no hardware or software changes.

# Remediation Road Blocks

1. LibreElec Kernel is outdated does not support the HDStar unit. This is due to contributors making breaking changes to the code base. _So upgrading to the latest LibreElec was not an option as the defects remain._
1. The version of TVHeadend in LibreElec is also old and buggy (thread issues on EPG).  _So upgrading to the latest LibreElec was not an option as the defects remain._

# Geting things working

1. Stock Arch Linux with Chris Lee's Update
1. Updated TV Headend
1. Dedicated RP3




