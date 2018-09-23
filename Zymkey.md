![Zymkey](https://www.zymbit.com/wp-content/uploads/2017/03/zymkey-2i-blue-arrow-white-bg-web.png)

[Learn more](https://www.zymbit.com/securing-raspberrry-pi/)

## Hide Those Keys!

Establishing a secure connection to anything in computing requires trusted keys. These keys usually take the shape of a very long unique string of characters that is logically bound to a single user. If some other user could gain access to this unique string, it would no longer be safe to use.

Here's an example with something we can all relate to; a username & password combination...

### Public Key == Username
A public key is used for users to identify and perform transactions with other users – equivalent to a username.

For instance, if I wanted to send someone else a message on an IM platform, I would need to know their username first. This is public information that can be shared.

### Private Key == Username+Password
A private key is used to validate that a user truly is who they say they are  – equivalent to a username/password combination.

You should never share your username/password with anyone. 

A security module such as Zymbit's Zymkey will allow us to build a trusted environment using it multi-facet fingerprint as shown in the image below.
![triple-secure](https://www.zymbit.com/wp-content/uploads/2018/07/trusted-data-from-sensor-to-AWS-IoT-8F.jpg)