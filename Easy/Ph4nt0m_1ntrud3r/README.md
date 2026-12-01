# Ph4nt0m 1ntrud3r

### **📝 Task:** 
> A digital ghost has breached my defenses, and my sensitive data has been stolen! 😱💻 Your mission is to uncover how this phantom intruder infiltrated my system and retrieve the hidden flag.

> To solve this challenge, you'll need to analyze the provided PCAP file and track down the attack method. The attacker has cleverly concealed his moves in well timely manner. Dive into the network traffic, apply the right filters and show off your forensic prowess and unmask the digital intruder!

> Find the PCAP file here Network Traffic PCAP file and try to get the flag.



### **📁 File provided:**
* `myNetworkTraffic.pcap` - a pcap file.


### **⌨️ Solution:**

First we'll inspect the pcap file:

```bash
tshark -r myNetworkTraffic.pcap
```

<p align ="center">
    <img src= "../Ph4nt0m_1ntrud3r/assets/step1.png" />
</p>

Here we see there is something wrong with this pcap file: A TCP 3-way handshake consists of SYN and ACK packets, they do not have any content in them, simply a confirmation of synchronization and acknowledgement. But here we see these SYN files have len > 0. So we'll write a command to print the contents out.

```bash
tshark -r myNetworkTraffic.pcap -Y "tcp.len > 0" -T fields -e "tcp.payload" | xxd -r -p
```

<p align ="center">
    <img src= "../Ph4nt0m_1ntrud3r/assets/step2.png" />
</p>

This commands takes the filter `tcp.len > 0` meaning it will filter out those frames with len over 0 (carries data) and then the fields we'll be displaying is `tcp.payload` which is the data of the frame itself, and finally take all the output, running them through `xxd -r -p`, transforming them from hex to text.

Here we see combinations of letters and numbers with equal signs, so we know its base64, but it is in disorder, so we'll rewrite the command so that it organizes the frames by the relative time, and then from hex to base64, and finally to text.

```bash
tshark -r myNetworkTraffic.pcap -Y "tcp.len > 0" -T fields -e "frame.time_relative" -e "tcp.payload" | sort -g | cut -f2 | xxd -r -p | base64 -d 
```

<p align ="center">
    <img src= "../Ph4nt0m_1ntrud3r/assets/step3.png" />
</p>


Here we get the flag at the end.

```bash
echo "academy{1t_w4snt_th4t_34sy_tbh_4r_298cb9ba}" > flag.txt
```


<p align ="center">
    <img src= "../Ph4nt0m_1ntrud3r/assets/step4.png" />
</p>


<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{1t_w4snt_th4t_34sy_tbh_4r_298cb9ba}`

  </div>
</details>

---

### **💡 Key takeaways:**

Know what normal traffic looks like so you can spot abnormal traffic. SYN packets only open a connection and normally carry no data (`Len=0`), so SYN packets with data are a sign something is hidden in them.

`tcp.len > 0` filters out the empty control packets and shows only packets that carry data.

`-T fields -e <field>` prints just the parts of a packet you want, e.g. `-e tcp.payload` for the data in hex, which `xxd -r -p` turns back into text.

Packets in a capture aren't always stored in the order they were sent. Sort by `frame.time_relative` to put split-up data back together in the right order.