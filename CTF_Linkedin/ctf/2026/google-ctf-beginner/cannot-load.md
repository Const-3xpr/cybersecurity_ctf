# 🟢 Cannot Load

<figure><img src="../../../.gitbook/assets/image (65).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (64).png" alt=""><figcaption></figcaption></figure>

1. 1st functionality(Capture\&Save): Let's test Capture\&Save functionality.

<figure><img src="../../../.gitbook/assets/image (66).png" alt=""><figcaption></figcaption></figure>

2. 2 requests 1 POST which has redirection and 2nd request is GET request.

<figure><img src="../../../.gitbook/assets/image (67).png" alt=""><figcaption></figcaption></figure>

3. interesting find 1: commented code inside source code.

<figure><img src="../../../.gitbook/assets/image (68).png" alt=""><figcaption></figcaption></figure>

4. 2nd Functionality(List Saves): it List the saves we Saved.

<figure><img src="../../../.gitbook/assets/image (69).png" alt=""><figcaption></figcaption></figure>

5. 3rd Funcitonality(Load): it load's the file we Saved.
6. all the saved files has expiry which means the Saved file get deleted after some time.

<figure><img src="../../../.gitbook/assets/image (71).png" alt=""><figcaption></figcaption></figure>

7. Loading wrong saved file gave us the error which revealed the path.

<figure><img src="../../../.gitbook/assets/image (72).png" alt=""><figcaption></figcaption></figure>

8. i intercepted the Capture\&Save and wrote `<script>` but it is santized.

<figure><img src="../../../.gitbook/assets/image (53).png" alt=""><figcaption></figcaption></figure>

9. tried path traversal got sanitized.

<figure><img src="../../../.gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>

10. used bypass and it worked but i need proof that it worked.

<figure><img src="../../../.gitbook/assets/image (55).png" alt=""><figcaption></figcaption></figure>

11. when i used path traversal to access my own files it gave violation error

<figure><img src="../../../.gitbook/assets/image (56).png" alt=""><figcaption></figcaption></figure>

12. back to interesting find no.1 it has words like NORMAL, autosave and also theme color which is shown in the home page which has color green `00ff00` -> RGB -> 0, 255, 0 so let's see if we can overwrite the color in config.json to confirm our path traversal.

{% code overflow="wrap" %}
```
filename=....//config.json&content={"theme_color"%3a+"%230000ff",+"bg_color"%3a+"%231a1a1a",+"difficulty"%3a+"NORMAL",+"allowed_dir"%3a+"saves",+"autosave"%3a+True}
```
{% endcode %}

<figure><img src="../../../.gitbook/assets/image (57).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (58).png" alt=""><figcaption></figcaption></figure>

13. color was supposed to be Blue but it seems i triggered some fallback well at least it confirms path traversal is triggering something.
14. After inspecting my payload i realized i was using `True` instead of `true` in autosave value as json is case sensitive on Boolean values.

{% code overflow="wrap" %}
```
filename=....//config.json&content={"theme_color"%3a+"%230000ff",+"bg_color"%3a+"%231a1a1a",+"difficulty"%3a+"NORMAL",+"allowed_dir"%3a+"/home/user",+"autosave"%3a+true}
```
{% endcode %}

<figure><img src="../../../.gitbook/assets/image (59).png" alt=""><figcaption></figcaption></figure>

15. it has turned blue so it soldify our proof now we change the directory of save file to root directory

{% code overflow="wrap" %}
```
filename=....//config.json&content={"theme_color"%3a+"%230000ff",+"bg_color"%3a+"%231a1a1a",+"difficulty"%3a+"NORMAL",+"allowed_dir"%3a+"/",+"autosave"%3a+true}
```
{% endcode %}

<figure><img src="../../../.gitbook/assets/image (60).png" alt=""><figcaption></figcaption></figure>

16. now i can see every directory

<figure><img src="../../../.gitbook/assets/image (61).png" alt=""><figcaption></figcaption></figure>

17. this is where save is and i used this payload: `..\/save_slot_1.dat` as file name for upload which gave error that revealed path.

<figure><img src="../../../.gitbook/assets/image (63).png" alt=""><figcaption></figcaption></figure>

18. we used path that was revealed in error and got the flag and also cookies keep on refreshing so make sure to refresh you session cookie. Type the file name and press `LOAD` button to access flag.
19. `saves/../` use this upload payload this also works.

<figure><img src="../../../.gitbook/assets/image (73).png" alt=""><figcaption></figcaption></figure>

{% code overflow="wrap" %}
```
CTF{r3pl4c3_0nc3_1s_n0t_3n0ugh}
```
{% endcode %}
