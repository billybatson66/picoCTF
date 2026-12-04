# PcapPoisoning

### **📝 Task:** 
> How about some hide and seek heh? Download this file and find the flag.


### **📁 File provided:**
* `trace.pcap` - a PCAP file.


### **⌨️ Solution:**

First is to always scan the frames:

```bash 
tshark -r trace.pcap 
```

<p align ="center">
    <img src= "../PcapPoisoning/assets/step1.png" />
</p>

There are suspicious packets, for example `SYN` packets has len, so we know there is content hiding in there:

```bash
tshark -r trace.pcap -Y "tcp.len > 0" -T fields -e "tcp.payload" | xxd -r -p
```

<p align ="center">
    <img src= "../PcapPoisoning/assets/step2.png" />
</p>


We see the same string repeated over and over again, these are noise and distractions, we can add 1 more step before putting the HEX to TEXT, by sorting them and removing duplicates:

```bash
tshark -r trace.pcap -Y "tcp.len > 0" -T fields -e "tcp.payload" | sort -u | xxd -r -p
```

<p align ="center">
    <img src= "../PcapPoisoning/assets/step3.png" />
</p>


<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{P64P_4N4L7S1S_SU55355FUL_1f7d0a45}`

  </div>
</details>


---


### **💡 Key takeaways:**

Know what normal traffic looks like so you can spot the abnormal. A SYN packet only opens a connection and normally carries no data (`Len=0`), so SYN packets *with* a payload are a sign something is hidden in them.

`tcp.len > 0` filters out empty control packets, and `-T fields -e tcp.payload` prints just the data (in hex), which `xxd -r -p` turns back into text.

When the real data is buried among repeated decoy packets, dedupe before decoding: pipe the payloads through `sort -u` so the noise collapses and the unique message stands out.