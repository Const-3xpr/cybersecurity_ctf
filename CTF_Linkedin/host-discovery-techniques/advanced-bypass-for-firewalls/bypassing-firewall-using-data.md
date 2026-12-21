# 🟡 bypassing firewall using data

{% code overflow="wrap" %}
```
nmap -sn -PS --data-length 25 --disable-arp-ping 10.0.2.15
```
{% endcode %}

Sometimes modern firewall looks for empty packets so adding random trailing bytes alters the signature size entirely, making it look like legitimate application metadata.

<figure><img src="../../.gitbook/assets/image (101).png" alt=""><figcaption></figcaption></figure>

the first 2 packet is normal TCP SYN ping scan then the following 2 are using `--data-length 25` just to show comparison
