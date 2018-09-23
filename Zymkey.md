![Zymkey](https://www.zymbit.com/wp-content/uploads/2017/03/zymkey-2i-blue-arrow-white-bg-web.png)

[Learn more](https://www.zymbit.com/securing-raspberrry-pi/)

## Keys?

Establishing a secure connection to anything in computing requires trusted keys. These keys usually take the shape of a very long unique string of characters that is logically bound to a single user. If some other user could gain access to this unique string, it would no longer be safe to use.

Here's an example with something we can all relate to; a username & password combination...

### Public Key == Username
A public key is used for users to identify and perform transactions with other users – equivalent to a username.

For instance, if I wanted to send someone else a message on an IM platform, I would need to know their username first. This is public information that can be shared.

### Private Key == Username+Password
A private key is used to validate that a user truly is who they say they are  – equivalent to a username/password combination.

Obviously you should never share your username/password with anyone.

## Protect the Keys!

For the same reason why one should never share a username/password combination, we need to ensure that our private keys are hidden in a secure location...

Would you ever leave your username/password info sitting on a piece of paper on your desk? Well regardless, you shouldn't.

Well then, where should we hide our piece of paper containing our login info? 

### File System == Sitting On Desk

Simply storing your login info on your desk, maybe in a stack of other miscellaneous papers is not the greatest idea. Anyone, who has access to your desktop could steal it and make a copy. – Storing your keys on your machine's hard drive can be like leaving your login info on your desk.

Most file systems do have security features that protect certain files/directories using user-level & application-level credentials via the operating system's role-based access control. But, none of these operating systems are bullet-proof so simply trusting our keys to sit on our hard-disk is usually not high enough security for securing thousands of dollars in Bitcoin.


### Secured Hardware Modules == Locked Inside Your Desk

Probably the best place to store your paper containing login info would be inside a locked drawer of your desk. Then, assuming you're the only one holding the keys to that drawer, you're the only one who has easy access to your login info.

A security module such as Zymbit's Zymkey allows for devices to store private keys in a place that isn't your machine's hard-disk (or equivalent) and access them in a secure way. That way, even if your operating system becomes compromised, your keys will not be given up so easily.

![triple-secure](https://www.zymbit.com/wp-content/uploads/2018/07/trusted-data-from-sensor-to-AWS-IoT-8F.jpg)

## More Layers == More Time

Even if you stored your piece of paper in a locked desk drawer, there are plenty of skillful locksmiths that could **eventually** pick just about any lock... The same goes with secured computing.

Most of our security protocols assume **not that someone couldn't break into them at all but instead, that someone could not break them in some reasonable time frame.** This is why the best solutions still involve some sort of password updates over a regular time interval.