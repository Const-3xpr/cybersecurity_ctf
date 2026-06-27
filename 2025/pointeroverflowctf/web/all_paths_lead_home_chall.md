## all_paths_lead_home_chall
![visit page](images/1.png)

Challenge name

### Step-1

![visit page](images/2.png)

1) let's visit the website

    - it's a very simple page so let's test the functionality of the web page by clicking 'Open' button to see what will happen
![visit page](images/3.png)

    - looks like LFI at first glance so let's test that first
![visit page](images/4.png)

    - a simple payload got blocked
![visit page](images/5.png)

    - in challenge they mentioned '/secret/' that we are not supposed to see
    - now we got 2 hints 1st it has legacy compatibility and 2nd the file location
![visit page](images/6.png)

    - when we visited file loaction at /docs/legacy.html we got 2 more hints 1st &legacy=1  maybe a parameter and it accepts UTF-7 encoding for legacy decoding
![visit page](images/7.png)

<hr/>

### Step-2

![visit page](images/8.png)

2) let's research about UTF-7

    - To represent non-ASCII Unicode characters, the encoder "shifts" into a special mode. This mode begins with a plus sign (`+`). The following characters are then encoded in a modified Base64 format, representing UTF-16 code units. This block of modified Base64 ends when a character not in the Base64 set is encountered. A hyphen (`-`) is often used as a specific delimiter to mark the end of the shifted sequence.

**source: chatGPT**
<br>
    - The start of these blocks of modified Base64-encoded UTF-16 is indicated by a + sign. The end is indicated by any character not in the modified Base64 set. If the character after the modified Base64 is a - (ASCII hyphen-minus) then it is consumed by the decoder and decoding resumes with the next character. Otherwise decoding resumes with the character after the Base64.

**source: wikipedia**
<br>
    - this site provided info: https://www.fileformat.info/info/unicode/char/002f/index.htm

![visit page](images/9.png)
    - then use hex to base64 converter
```+AC8-```
    - special mode or shift mode and for ```.```
```+AC4-```
    - so:
```+AC4-+AC4-+AC8-secret+AC8-flag.txt```

![visit page](images/10.png)
    - many ctf put their flag in flag.txt and don't forget URL encode the payload and put legacy=1 parameter otherwise it won't work
