<h1> Project 3: File System</h1>

### !!Notes Mile stone 1 and 2 is implemented, but not for 3.  

<h4> Milestone1  </h4>
&emsp; Goal: Expand the maximum size of afile   

<h4> Milestone2 </h4>
&emsp; Goal : Implement the pread, pwrite system call   

&emsp;• int pwrite(int fd, void* addr, int n, int off);    
&emsp;• int pread(int fd, void* addr, int n, int off);    
<h4> Milestone3 </h4>

&emsp; Goal: Implement the sync system call  
&emsp;• int sync(void);  
&emsp;• int get_log_num(void); //return log.lh.nvalue  

---

<h2>Mile Stone 1. Expand the maximum size of a file  </h2>

Original xv6's File System image size is smaller than maximum file size we want.  
(FS's 1000 block big, single file would be about 1GB (1<<30) byte after implementataion),   
So, I expanded `FSSIZE` to be 10,000,000. Thus, file system size is now about 4.096GB, we can check them by ls keyword outside xv6.  
**It's not enough, but I changed FSSIZE to be 40,000 by looking question on piazza.**

![image](/uploads/6336c412667bd148212c3cd9d10c253e/image.png)
  
Originally, in xv6 maximum file size is about 70KB.  
Implementing triple indirection block, file size can grow up to about 1GB (about 2^21 blocks).  

**1. Create Large File**  

Changed 
1. fs.c:bmap() for triple block indirection, 
2. itrunc() for stress test.  

I'll introduce only triple indirection implement in fs.c:bmap()  

```
  // TRIPLE INDRIECT 
  bn -= (1<<14);
  if (bn < (1<<21)){

    // TINDIRECT_IDX 12
    if((addr = ip -> addrs[TINDIRECT_IDX]) == 0){
      ip -> addrs[TINDIRECT_IDX] = addr = balloc(ip->dev);
    }

    // LEV 1 block (only for indirection)
    bp = bread(ip->dev,addr);
    a = (uint*) bp -> data;

    if((addr = a[bn >> 14]) == 0){
      a[bn >> 14] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    // LEV 2 block (only for indirection)
    bp = bread(ip->dev,addr);
    a = (uint*) bp -> data;

    if((addr = a[0x7F & (bn >> 7)]) == 0){
      a[0x7F & (bn >> 7)] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    // LEV 3 block (data block)
    bp = bread(ip->dev,addr);
    a = (uint*) bp -> data;

    if((addr = a[0x7F & bn]) == 0){
      a[0x7F & bn] = addr = balloc(ip->dev); // allocating data block
      log_write(bp);
    }
    brelse(bp);

    return addr;
  }
```

I made **bigtest.c** to check if my implementation is correct, and added it to Makefile.  
It opens file with name "bigtest.out", there, write array named `buf` 100 times, then closed the file.
```
for (int i=0;i<100;i++){
    printf(1, "[%d]th 1,000,000 write start \n",i+1);
    if((n = write(fd,buf,BIGSIZE)) < 0)
      printf(1,"[proc]writing failed\n");
  }
```
here, `buf` is array of character type with size `BIGSIZE`, which is defined to be 1,000,000.
total bytes written would be 100,000,000.

![image](/uploads/75ff301f8d8694074caac7a18189bb2a/image.png)
  
After execution of bigtest on sh,  
by existing 'ls' command, we can check file's size in bytes.  

![image](/uploads/50b44b7c98af677288ef6f37547176d9/image.png)

maximum file size when use only Double Indirection is about 8,000,000 (1<<23).  
Here, size of the file is 100,000,000. It exceeds 8,000,000, which means surely triple-indirection implemented.  
  
**2. Read a Large File Correctly**

Actually, it was too big  
After creation, we can look of file with existing 'cat' command.  
What I wrote in bigtest.out is as follows.  
![image](/uploads/3c57b405d616e25b6e391f37614b21a4/image.png)
`buf` is string of length `BIGSIZE` which is defined to be 1000000.  the array is written to the file 100 times consequently.  
For every 512 bytes, in `buf` , it's character is repeated like 000 ... 000, 111 .... 111, ..... , 999....9
![image](/uploads/f699de760d6cc351050da8ba19a42fd2/image.png)
After a lot of minutes, 0.1GB is read..   
  
**3. Stress Test**

Different from bigtest.c above, in stress.c,  
bigtest.c file creation and writing code section is followed by `unlink` of open file name, and they are enclosed with 'another' loop. (loop for stress)   
To check If deletion is successful, I adjusted `FSSIZE` to 100,000. (divided by 10 temporarily)  
Now File System Image size is about 400 MB, which is bigger than bigtest.out, whose size is 10^8 byte, thus 100 MB.  
After creation and deletion 100 times, without Stress resolutuion, it would be out of disk bound.   

![image](/uploads/115a2aa2903f838af78eec5e2dbf07f9/image.png)
  
It creates, and deletes **stress.out file** `TIMES` times which is defined to be 100.  

![image](/uploads/dbfab405398a97e086e8b1f487507fec/image.png)

Each creation and deletion takes too much time..  
So I reduced FSSIZE to be 10000 (5MB), file size to be 2,000,000(2MB) and tested again. 

![image](/uploads/9967cfb1a264a64ef402a7d64f217b58/image.png)  
  
![image](/uploads/673382fe9806cf34434eb5482607d1f2/image.png)

As above, freeing works well.  

<h2>Mile Stone 2. Implement the pread, pwrite system call</h2>  

I added pread, pwrite system call.  
Actual definition of those are in **file.c**.  
No further explanation about how I added system call, because it has been done too many times.  
  
To explain pread, pwrite implementation,  
I called pread with offset (which is `not zero`) several times, and compared it with read,write system call results.  

<h4> 1. `read` vs `pread`</h4>  
initially, I wrote `buf` array, who contains 1000 consecutive 'abcdefghij'. it's total length is 10000, into **pread.out**.  

![image](/uploads/323a7fd94ea7bc8ca93c9d17335f2d52/image.png)

* Calling 10 times of  

> read("pread.out", sentence, 8)

&emsp; total 80 character is read, sequentially. but it's twisted,  because offset is automatically increased by read() system call. 
  
---

* Calling 10 times of  

> pread("pread.out", sentence, 8, 11) //offset is 11

&emsp; total 8 character is read, it's index is [11:18], by array setting I did, sentence is expected to start from 'b' to 'i', which is exactly what I got.  
&emsp; same 8 characters is printed 10 times.  
  
<h4> 2. `write` vs `pwrite`</h4>  
initially, I wrote `buf` array, who contains 150 consecutive '-' character, into **pwrite.out**.  
Opening the file for the first time, its' offset is set to 0.  

![image](/uploads/f8c4642049fd5f89598fc46c77e9949c/image.png)

* Calling 10 times of  

> write("pwrite.out", sentence, 10)

&emsp; total 100 character is written, sequentially.    

---
  
* On the other hand,
  
Calling 10 times of  
> write("pwrite.out", sentence, 10, 10)

&emsp; total 10 characters are actually written, because offset is not increased,  

10 characters are overwritten for 10 times.  

<h2>Mile Stone 3. Implement the sync system call  </h2>  
&emsp;• int sync(void);  
&emsp;• int get_log_num(void); //return log.lh.nvalue  

I added system calls interface (get_log_num() is actually implemented), but **could not Implement other requirements. (buffered wrtie function.) **  

Original File system always, when end_op() is called and there were no other begin_op() called by other processes,  
Flush 
1. log-block  
2. log-header  
3. data-block  
So far It was guaranteed that log would not lack of memory, because every end_op() truncates log buffer.  
After Implementation, even if end_op() called by some process, if not need, Flush do not occurs.  
because, every lock-filling function (log_write call) should be followed by checking-overflow procedure.  
I might need to add `sync` in `log_write` function.  


