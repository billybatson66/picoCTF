# Verify

### **📝 Task:** 
> People keep trying to trick my players with imitation flags. I want to make sure they get the real thing! I'm going to provide the SHA-256 hash and a decrypt script to help you know that my flags are legitimate. ssh -p 32278 ctf-player@chatelaine.cylabacademy.net

>Using the password 647e170e. Accept the fingerprint with yes, and ls once connected to begin. Remember, in a shell, passwords are hidden!

>    Checksum: 992ab57cda630d0d5ebbaf49928590aa91f2a063851f640ab7341146641b33dd

>   To decrypt the file once you've verified the hash, run ./decrypt.sh files/<file>.




### **📁 File provided:**
* None — the files are on the challenge server, reached over SSH.


### **⌨️ Solution:**

After we've connected through the server via SSH, we can begin to inspect the files.

```bash
ls
```

<p align ="center">
    <img src= "../Verify/assets/step1.png" />
</p>

Here we have a `checksum.txt`, so we'll hash every file in `files` and find the file that has the same hash as our `checksum.txt`

```bash
sha256sum files/* | grep -f checksum.txt
```

<p align ="center">
    <img src= "../Verify/assets/step2.png" />
</p>

`sha256sum files/*` prints the hash of every file, and `grep -f checksum.txt` takes the search pattern from `checksum.txt`, so only the matching file is shown.

Now that we've verified which file is real, we'll decrypt it:

```bash
./decrypt.sh files/3da94fae
```

<p align ="center">
    <img src= "../Verify/assets/step3.png" />
</p>



<details>
  <summary>Click to reveal spoiler</summary>
  <br>
  <div align="center">

  ### `academy{trust_but_verify_3da94fae}`

  </div>
</details>

---

### **💡 Key takeaways:**

A hash is a fingerprint of a file's contents. The same file always gives the same hash, and any change gives a completely different one, so hashes are used to check that a file is the genuine one.

`sha256sum` computes a file's SHA-256 hash (`md5sum` and `sha1sum` do the same with older algorithms). You can tell the type by length: MD5 = 32 characters, SHA-1 = 40, SHA-256 = 64.

