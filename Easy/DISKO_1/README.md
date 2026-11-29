# DISKO_1

### **📝 Task:** 
> Can you find the flag in this disk image?
> HINTS: Maybe Strings could help? If only there was a way to do that?


### **📁 File provided:**
* `disko-1.dd.gz` - A disk image, gunzipped


### **⌨️ Solution:**

We'll decompress the file.

```bash
gunzip disko-1.dd.gz
```

<p align ="center">
    <img src= "../DISKO_1/assets/step1.png" />
</p>

We'll check the hints, and it says to use strings, so lets try it:

```bash
strings disko-1.dd
```

<p align ="center">
    <img src= "../DISKO_1/assets/step2.png" />
</p>

We see that it goes on forever, and there's a lot of noise, we'll filter it out. Knowing that the flag is wrapped in the format of: `academy{...}`, we'll filter the noise out, printing only results that has `academy` (with -i so it ignores case sensitivty):

```bash
strings disko-1.dd | grep -i "academy"
```

<p align ="center">
    <img src= "../DISKO_1/assets/step3.png" />
</p>


We found the flag, so we'll put the flag in a flag.txt:

```bash
strings disko-1.dd | grep -i "academy" > flag.txt
```

<p align ="center">
    <img src= "../DISKO_1/assets/step4.png" />
</p>



<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{1t5_ju5t_4_5tr1n9_3f20e35d}`

  </div>
</details>

---

### **💡 Key takeaways:**

`strings` pulls human-readable text out of any binary or disk image, which is often the fastest first move in a forensics challenge, try it before anything complex.

A disk image holds huge amounts of readable text, so pipe `strings` into `grep` to cut the noise. Filtering by the known flag format (`strings disko-1.dd | grep -i "academy"`) jumps straight to the answer.

You don't always need to mount the image or browse the filesystem — if data was ever written to the disk, it can sit in the raw bytes and `strings` will find it even with no real files present.

`-i` makes `grep` case-insensitive, so you catch the flag whether it's written `academy`, `Academy`, or `ACADEMY`.