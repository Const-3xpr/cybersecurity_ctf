## what_mine_is_yours_chall
![visit page](images/what_mine_is_yours/1.png)

Challenge name

![](images/what_mine_is_yours/2.png)

  - first unintended way
  - very simple looking website which has only sign in button so we will do the usual test functionality and see where it goes
![](images/what_mine_is_yours/3.png)

  - one click made 3 request we will analyze all the 3 one by one
![](images/what_mine_is_yours/4.png)

  - it set's cookie
![](images/what_mine_is_yours/5.png)

  - it sets cookie in next request
![](images/what_mine_is_yours/6.png)

  - got api token and as the chall says we will go to /api/flag and put this api token in X-Flag-Token
![](images/what_mine_is_yours/7.png)

  - it says not found
  - next i decided to change request methods because in response headers of  /login request it says access control allow methods GET, POST, OPTIONS and i without any thought behind it tried it
![](images/what_mine_is_yours/8.png)

![](images/what_mine_is_yours/9.png)

  - very interesting error just because i changed method of request
  - so i added cookie from our session as it say 'not authenticated'
![](images/what_mine_is_yours/10.png)

  - i don't know how but it worked
  - my real intention was changing method to see if there's any different outcome and yes it did but i didn't expect i was on my way to flag but when i put my own cookie because it said 'not authenticated' and gave 401 unauthorized error flag shouldn't have revealed, i tried this challenge 2 times(my first try and 2nd try while posting this challenge) with different cookies and token result was same.
