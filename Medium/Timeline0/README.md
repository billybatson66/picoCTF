# Timeline0

### **📝 Task:** 
> Can you find the flag in this disk image? Wrap what you find in the academy{} flag format.  


### **📁 File provided:**
* `partition4.img` - A disk image.


### **⌨️ Solution:**

Same as the Timeline1 probleml, we'll just inspect the main directories to see what would be out of the ordinary.

```bash
fls -m / partition4.img > main.txt
mactime -b main.txt > main.csv
cat main.csv
```


<p align ="center">
    <img src= "../Timeline0/assets/step1.png" />
</p>

So we'll start by inspecting the bin directory, because usually its the most suspicious one.

```bash
fls -m / partition4.img 22 > bin.txt
mactime -b bin.txt > bin.csv 
cat bin.csv
```

<p align ="center">
    <img src= "../Timeline0/assets/step2.png" />
</p>


Here it becomes more obvious, the first regular file was created on Jan 02 1985, so we'll check it out.

```bash
icat partition4.img 4945
```

<p align ="center">
    <img src= "../Timeline0/assets/step3.png" />
</p>


And finally, base64, we'll decode it and put it in the flag txt.

```bash
icat partition4.img 4945 | base64 -d > flag.txt
```

<p align ="center">
    <img src= "../Timeline0/assets/step4.png" />
</p>


<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{71m311n3_0u7113r_h3r_43a2e7af}`

  </div>
</details>

---

### **💡 Key takeaways:**

`Timestomping` is modifying and tampering the metadata ($STANDARD_INFORMATION) of a directory/file, which can be detected by comparing them with $FILE_NAME to check its validity, using `istat`, but in this case we won't be needing it since the time is absurd and obvious.