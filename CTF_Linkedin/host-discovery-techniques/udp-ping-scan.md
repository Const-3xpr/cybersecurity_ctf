# 🔴 UDP ping scan

{% code overflow="wrap" %}
```
nmap -sn -PU 10.0.2.15 --disable-arp-ping
```
{% endcode %}

`--disable-arp-ping` we might have to disable ARP ping and use one host otherwise it uses default ARP protocol.

<figure><img src="../.gitbook/assets/image (84).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (85).png" alt=""><figcaption></figcaption></figure>
