# Tasks 

This task would require two machines to work with. Yet, this is still an individual task.

## Prerequisite  

Assume you have already logged into itc99 and are planning to use itc98. Create an account name `student99` on both machines. 

```
root@itc99> adduser student99
root@itc99> passwd student99
# you need to enter password for student99
```

Repeat the above by ssh to itc98.

```
root@itc99> ssh itc98
# you need to enter password
root@itc98> adduser student99
root@itc98> passwd stduent99
```

Now you should be able to login these two machine using the account `student99`.

# Create public key on the client (itc98).

* Login to itc98 as student99 using ssh.
* Generate a DSA public key by `ssh-keygen -t dsa`. Just press enter all the way.
* A pair of public/private key will be under the folder `.ssh` under your home. Private key: `id_dsa`. Public key: `id_dsa.pub`. 
* Copy the public key to itc99 using `scp` command. `scp ~/.ssh/id_dsa.pub student99@itc99:./`

# Import the public key into authorized_keys on the host (itc99).

* Create the folder .ssh under your home directory with permission 700.
* Copy (Append if exist) the content of the public key into a file `.ssh/authorized_keys`.
* Make sure the permission of authorized_keys is 640.

# Try login from itc98 to itc99 without password.

Use ssh to login from itc98 to itc99 again and see if password is needed. 

# TODO

On the workbook write down the files that you found in the .ssh folder of your client (itc98) and host (itc99). Explain the function of these files.
