# 🔵 Behind the curtain

<figure><img src="../../../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

description mentioned AWS

***

### Website:

<figure><img src="../../../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

### SSRF testing:

<figure><img src="../../../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

so ip addresses are not allowed\
![](<../../../../.gitbook/assets/image (4).png>)

<figure><img src="../../../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../../.gitbook/assets/image (6).png" alt=""><figcaption></figcaption></figure>

SSRF confirmed

now it said AWS in description let's try using AWS IP but IP is not allowed so let's bypass it

### AWS IP bypass:

<figure><img src="../../../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

i used octal to bypass IP restriction and got AWS directory let's enumerate

<figure><img src="../../../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

{% code overflow="wrap" %}
```
http://0251.0376.0251.0376/latest/meta-data/
```
{% endcode %}

<figure><img src="../../../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

{% code overflow="wrap" %}
```
http://0251.0376.0251.0376/latest/meta-data/iam/security-credentials/meta_problem_more_than_meets_the_eye
```
{% endcode %}

got whole credentials with token

***

### Switching to AWS pentesting:

<figure><img src="../../../../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

using aws credentials

{% embed url="https://www.intigriti.com/researchers/blog/hacking-tools/hacking-misconfigured-aws-s3-buckets-a-complete-guide#2-testing-for-misconfigured-read-permissions-in-aws-s3" %}

<figure><img src="../../../../.gitbook/assets/image (282).png" alt=""><figcaption></figcaption></figure>
