# 🔴 ICMP ECHO ping scan

{% code overflow="wrap" %}
```
nmap -sn -PE --disable-arp-ping 10.0.2.15
```
{% endcode %}

<figure><img src="../.gitbook/assets/image (86).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (87).png" alt=""><figcaption></figcaption></figure>

i observed the usual `ping` command has data and bigger in length while this is smaller and no data

ping sweep makes to go to default `ARP` protocol.
