# Mob psycho

### **📝 Task:** 
> Can you handle APKs?
> Download the android apk.


### **📁 File provided:**
* `mobpsycho.apk` - an APK file


### **⌨️ Solution:**

For apks, they work the same as a zip file, you can run `file` on them and it'll tell you it's a zip file. So for an apk, try unzipping it:

```bash 
unzip mobpsycho.apk -d mobpsycho_extracted/
```

<p align ="center">
    <img src="../Mob_psycho/assets/step1.png?v=2" />
</p>

If you look around the folders, you'll find out that there are too much to inspect, so we'll try to look around all of these directories with 1 command:

```bash
cd mobpsycho_extracted
find . -type f -exec strings {} \; | grep flag
```

This command allows us to look for every file `-type f` inside our working directory then executing `strings` on every one of them, finally taking those output and filtering them for the `flag` keyword

<p align ="center">
    <img src= "../Mob_psycho/assets/step2.png" />
</p>

Here we see out of all the files, there is a `flag.txtUT` which look oddly suspicious, so we'll inspect that: (The UT isn't part of the name, it's ZIP timestamp metadata that strings printed right after the filename. The real file is flag.txt.)

```bash
cd res/color
cat flag.txt
```

<p align ="center">
    <img src= "../Mob_psycho/assets/step3.png" />
</p>

Here its in HEX (base 16), we can see numbers and letters not exceeding `f`, so we know its base16:

```bash
cat flag.txt | xxd -r -p
```

<p align ="center">
    <img src= "../Mob_psycho/assets/step4.png" />
</p>


<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{ax8mC0RU6ve_NX85l4ax8mCl_19b24be9}`

  </div>
</details>


---


### **💡 Key takeaways:**

An APK is just a ZIP archive, run `file` on it to confirm, then `unzip` it to inspect the contents like any folder.

When there are too many files to check by hand, sweep them all at once: `find . -type f -exec strings {} \; | grep <keyword>` runs `strings` on every file and filters the output. A file whose name breaks its folder's pattern (here, a `.txt` sitting in `res/color/`, which should only hold `.xml`) is the thing to inspect.

Recognize hex: only digits 0 to 9 and letters a to f, usually even-length. Decode it back to text with `xxd -r -p` (`-r` reverse, `-p` plain hex).