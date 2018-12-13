In this page we will explain the possible attack vectors our adversaries might take to compromise our assets.


***
# Attack Surfaces Tree
Asset: User login credentials.
Adversary: Outsider, Active, Unlimited power.


# Design Solutions
To tackle the man in the middle vector, we implement a non ephemeral Elliptic Curve Diffie-Hellman solution, which thanks to RSA signature we can ensure that the public information exchanged by Diffie-Hellman is not compromised.