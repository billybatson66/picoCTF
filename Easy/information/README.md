# information

### **📝 Task:** 
> Files can always be changed in a secret way. Can you find the flag? cat.jpg



### **📁 File provided:**
* `cat.jpg` - A seemingly normal jpg image.


### **⌨️ Solution:**

Okay so first we'll view the image to check for abnormalities:

```bash
eog cat.jpg
```

<p align ="center">
    <img src= "../information/assets/step1.png" />
</p>

Nothing out of the ordinary, we'll check the file type and metadata:

```bash
file cat.jpg
exiftool cat.jpg
```

<p align ="center">
    <img src= "../information/assets/step2.png" />
</p>

Here we see a familiar string in the `License` section, its base64 encoded so we'll decode it and there we have our flag.

```bash
echo "YWNhZGVteXt0aGVfbTN0YWRhdGFfMXNfbW9kaWZpZWR9" | base64 -d > flag.txt
```

<p align ="center">
    <img src= "../information/assets/step3.png" />
</p>


<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{the_m3tadata_1s_modified}`

  </div>
</details>

---

### **💡 Key takeaways:**

An image can look completely normal while hiding data in its metadata. Run `exiftool` on any media file (images, audio, video) early, since fields like License, Comment, Author or Copyright are easy to edit and common hiding spots.

Learn to recognize Base64: a string of upper/lowercase letters, digits, `+` and `/`, sometimes ending in `=` or `==`. A field that should hold normal text but contains a string like that is worth decoding.
