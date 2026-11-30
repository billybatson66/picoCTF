# Glory of the Garden

### **📝 Task:** 
> This file contains more than it seems. Get the flag from garden.jpg.



### **📁 File provided:**
* `garden.jpg` - a JPG image.


### **⌨️ Solution:**

Okay so first we'll view the image to check for abnormalities:

```bash
eog garden.jpg
```

<p align ="center">
    <img src= "../Glory_of_the_Garden/assets/step1.png" />
</p>

Nothing out of the ordinary, we'll check the file type and metadata:

```bash
file garden.jpg
exiftool garden.jpg
```

<p align ="center">
    <img src= "../Glory_of_the_Garden/assets/step2.png" />
</p>

Still nothing so we'll check the HEX:

```bash
xxd garden.jpg
```

<p align ="center">
    <img src= "../Glory_of_the_Garden/assets/step3.png" />
</p>


Here we get the flag at the end.

```bash
echo "academy{more_than_m33ts_the_3y336c4fc727}" > flag.txt
```

There is also a faster way to solve this challenge:

```bash
strings garden.jpg
```

<p align ="center">
    <img src= "../Glory_of_the_Garden/assets/step4.png" />
</p>


<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{more_than_m33ts_the_3y336c4fc727}`

  </div>
</details>

---

### **💡 Key takeaways:**

Data can be appended after the end of a file. A JPEG ends with the bytes `FF D9`, and image viewers stop reading there, so anything added afterwards is invisible in the picture but still in the file.

When metadata comes up empty, look at the raw bytes. `xxd file`.

`strings file ` searches every readable piece of text in the file at once, so it catches hidden text wherever it sits.