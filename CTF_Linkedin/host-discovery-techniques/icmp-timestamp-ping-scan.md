# 🔴 ICMP timestamp ping scan

{% code overflow="wrap" %}
```
nmap -sn -PP --disable-arp-ping 10.0.2.15
```
{% endcode %}

<figure><img src="../.gitbook/assets/image (88).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (89).png" alt=""><figcaption></figcaption></figure>

<mark style="color:red;">**This ping method is effective in identifying whether the destination host machine is active, specifically in the condition where the administrator blocks the traditional ICMP ECHO ping requests.**</mark>
