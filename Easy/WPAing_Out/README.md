# WPA-ing out

### **📝 Task:** 
> I thought that my password was super-secret, but it turns out that passwords passed over the AIR can be CRACKED, especially if I used the same wireless network password as one in the rockyou.txt credential dump. Use this 'pcap file' and the rockyou wordlist. The flag should be entered in the academy{XXXXXX} format.


### **📁 File provided:**
* `wpa-ing_out.pcap` - A pcap file.


### **⌨️ Solution:**

Okay so this level is simple, we see the word `AIR` and `CRACKED` being written in all uppercase so we know to use `aircrack-ng`, it also hints at us to use the `rockyou.txt` word list to crack the password so thats what we'll do.

```bash
aircrack-ng -w /home/billybatson/Documents/billy/CTFs/Word_List/rockyou.txt wpa-ing_out.pcap
```

<p align ="center">
    <img src= "../WPAing_out/assets/step1.png" />
</p>

We get the flag `mickeymouse`, we'll wrap it in the flag format and then put it in flag.txt.

```bash
echo "academy{mickeymouse}" > flag.txt
```

<p align ="center">
    <img src= "../Wpaing_out/assets/step2.png" />
</p>


<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{mickeymouse}`

  </div>
</details>

---

### **💡 Key takeaways:**

The all-caps words in a challenge description are often a hint at the tool or technique — `AIR` and `CRACKED` pointed straight to `aircrack-ng`.

WPA/WPA2 WiFi passwords can be recovered offline if the capture contains the 4-way handshake (the EAPOL packets) and the password is weak enough to appear in a wordlist like rockyou.txt.

`aircrack-ng` takes the handshake already saved in the .pcap and tests wordlist entries against it until one matches.
