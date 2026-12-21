# 🟢 Forum Defender\_Part\_3

<figure><img src="../../../.gitbook/assets/image (254).png" alt=""><figcaption></figcaption></figure>

1. in the previous part\_1 we got profile of admin but in that there was password hash which is crackable with crackstation:

<figure><img src="../../../.gitbook/assets/image (255).png" alt=""><figcaption></figcaption></figure>

{% code overflow="wrap" %}
```
19891126afaf11938d329b9ad845ba39
```
{% endcode %}

<figure><img src="../../../.gitbook/assets/image (256).png" alt=""><figcaption></figcaption></figure>

{% code overflow="wrap" %}
```
I'mtired0fhackers%
```
{% endcode %}

2. we got the password but the problem is mfa so let's see our own mfa in action to figure it out:

<figure><img src="../../../.gitbook/assets/image (257).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (258).png" alt=""><figcaption></figcaption></figure>

so to create QR we need name and secret

we have admin secret from profile:

<figure><img src="../../../.gitbook/assets/image (259).png" alt=""><figcaption></figcaption></figure>

{% code overflow="wrap" %}
```
otpauth://totp/ForumDefender:admin?secret=KVKFKNIYFVDE223L&period=30&digits=6&algorithm=SHA1&issuer=ForumDefender
```
{% endcode %}

3. authenticate with cracked admin password and forged mfa:

<figure><img src="../../../.gitbook/assets/image (260).png" alt=""><figcaption></figcaption></figure>

got the admin dashboard and flag

{% code overflow="wrap" %}
```
CTF{y0ur_MFA_is_my_MFA_n0w}
```
{% endcode %}
