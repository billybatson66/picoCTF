# hideme

### **📝 Task:** 
> Every file gets a flag. The SOC analyst saw one image been sent back and forth between two people. They decided to investigate and found out that there was more than what meets the eye 


### **📁 File provided:**
* `flag.png` - an PNG image


### **⌨️ Solution:**

First step always will be to check the file's info and metadata:

```bash 
file flag.png
exiftool flag.png
```

<p align ="center">
    <img src= "../hideme/assets/step1.png" />
</p>

Nothing unusual so we'll do `xxd`: 

```bash
xxd flag.png
```

<p align ="center">
    <img src= "../hideme/assets/step2.png" />
</p>

Here we see that the flag is hidden within the data of the file.

There's also an easier way to do this as well:

```bash
strings flag.png
```

<p align ="center">
    <img src= "../hideme/assets/step3.png" />
</p>

And there's a slightly more complicated way to get the flag also, which is through binwalk, binwalk detects other files embedded inside (hence the challenge name `hideme`):

```bash
binwalk flag.png
```

<p align ="center">
    <img src= "../hideme/assets/step4.png" />
</p>

We see that there's other files hidden inside, so we'll extract them.

```bash
binwalk -e flag.png
```

<p align ="center">
    <img src= "../hideme/assets/step5.png" />
</p>

<p align ="center">
    <img src= "../hideme/assets/step6.png" />
</p>

<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{Hiddinng_An_imag3_within_@n_ima9e_ba7f84d1}`

  </div>
</details>


---


### **💡 Key takeaways:**

Data can be hidden inside a valid image without breaking it, it is often appended after the PNG's end marker (IEND) or embedded in the file's bytes, invisible when the image is viewed normally.

After `file` and `exiftool` come up clean, inspect the raw bytes. `strings flag.png` pulls readable text out of the whole file in one step.

`binwalk flag.png` detects files embedded inside other files (an "image within an image"), and `binwalk -e flag.png` extracts them.