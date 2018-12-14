In this page we will define our assets, stakeholders, adversaries and explain the possible attack vectors our adversaries might take to compromise our stakeholders assets.

***
## Assets
Our main assets are:
* User login credentials which are username and password.
* User messages exchanged on the app
* Server availability

***
## Stakeholders
Our stakeholders are:
* Users of the chat
* Server

***
## Adversaries
We will define the following adversaries for each of our stakeholder assets.
1. {User, Login credentials} 
* Outsider.
* Limited resources.
* Active.
An example could be a black hat hacker.

2. {User, Messages}
* Outsider.
* Limited resources.
* Active.
An example could be a jealous boyfriend/girlfriend/non-binary-friend trying to read his partner conversations.

3. {Server, Availability}
* Outsider.
* Unlimited resources.
* Active.
An example could be an organization who disagrees with application vision and wants to harm it.

4. {User, Messages}
* Insider.
* Limited resources.
* Active.
An example could be a unsatisfied worker or an administrator trying to sell data to publicity agencies.

***
## Attack Surfaces Tree
Asset: User login credentials.
Adversary: Outsider, Active, Limited power.

![](https://github.com/Slim-ua/CECS-478-Client/blob/master/multimedia/Attack_Surface_1.png)

## Design Solutions
* To tackle the man in the middle vector our credentials are sent over TLS 1.3, however a better approach would be implementing a remote login in order to add a second layer of protection.
* To mitigate the simple but effective shoulder surfer attack, our password input is hidden, that is, there is no output on the user screen. While this does not achieve a 100% efficacy, it ads an extra layer so it is more difficult to perform this attack.
* Regarding a possible fake application through a phising attack, there is not a design protection against it, since we do not implement an application authenticity check for API calls everyone could fake the app and make it behave the same. That is a future upgrade given more time.
* SQL injection cannot be used against our implementation since we are using MongoDB, a non SQL database.
* To bruteforce all the credentials first access to the AWS instance might be gained, since the only way to log into the instance is through ssh, first RSA private key has to be bruteforced or obtained by installing malware on admin computer. While the first is infeasible, the second one can be feasible. However, as credentials are not plaintext stored, they might be bruteforced. So security in layers solves our problem.
* Also a bruteforce on a single user could be easily done since there is not minimum length policy on passwords (which even being long are entropy lacking) but also there is not limit of attempts. So the weakness of a password plus no attempt limit are a feasible vector attack even for a limited power adversary.
* A rainbow attack is blocked by the use of a high salt which will make it computationally infeasible for the majority of attackers, however the security could be improved by using an slow hash function as scrypt instead of bcrypt, which is the one used at the moment.
* Finally, for social engineering methods or keylogging on client side, there is no protection implemented in this chat.

***
## Attack Surfaces Tree
Asset: Server availability.
Adversary: Outsider, Active, unlimited power.
![](https://github.com/Slim-ua/CECS-478-Client/blob/master/multimedia/Attack_Surface_2.png)
## Design solutions
* Ping of Death consists on sending a malformed or corrupted malicious ping to the server, for example a ping having size bigger than usual, since sending a ping packet larger than 65,535 bytes violates the Internet Protocol, attackers would generally send malformed packets in fragments. When the server attempts to reassemble the fragments and ends up with an oversized packet, memory overflow could occur and lead to various system problems including crash. To mitigate this attack two options can be taken, drop all ICMP messages or selectively block fragmented pings. However any of this aproaches has been implemented.
* To solve ping flooding attacks, limiting the number of ping requests and the rate they can be accepted is a good solution. Also the ICMP messages dropping can be a good aproach. However any of this aproaches has been implemented.
* Finally, thanks we are using AWS EC2, AWS Shield provides a sufficient protection against DDoS attacks.

***
## Attack Surfaces Tree
Asset: User message.
Adversary: Outsider, Active, Limited power.
![](https://github.com/Slim-ua/CECS-478-Client/blob/master/multimedia/Attack_Surface_3.png)
## Design solutions
* If the user is connected to a compromised access point, since the messages are encrypted with AES256 when they come into the client and when they leave it, there attacker would have to bruteforce the message.
* Since our messages are over TLS and AES256 encrypted, a man in the middle would not see the messages plaintext.
* Regarding a shoulder surfer, there is no implementation to protect against this vector attack.
* Regarding a possible fake application through a phising attack, there is not a design protection against it, since we do not implement an application authenticity check for API calls everyone could fake the app and make it behave the same. That is a future upgrade given more time.
* SQL injection cannot be used against our implementation since we are using MongoDB, a non SQL database.
* To bruteforce the messages, first access to the AWS instance might be gained, since the only way to log into the instance is through ssh, first RSA private key has to be bruteforced or obtained by installing malware on admin computer. While the first is infeasible, the second one can be feasible. However, as messages are AES256 encrypted, they might be bruteforced. So security in layers solves our problem. 
* Finally, for keylogging on client side, there is no protection implemented in this chat.

***
## Attack Surfaces Tree
Asset: User message.
Adversary: Outsider, Active, Limited power.
![](https://github.com/Slim-ua/CECS-478-Client/blob/master/multimedia/Attack_Surface_4.png)

* To tackle the man in the middle vector, we implement a non ephemeral Elliptic Curve Diffie-Hellman solution, which thanks to RSA signature we can ensure that the public information exchanged by Diffie-Hellman is not compromised. **However, due to a design flaw, RSA public keys are exchanged trhough the server which could impersonate the receiver of the message, so there is not actual protection. To achieve it RSA public keys must be exchanged out of the band.**
* The other way an insider could read messages is by bruteforcing AES256 which is computationally infeasible since his limitation of power.