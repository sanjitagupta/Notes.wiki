https://help.github.com/enterprise/2.6/user/articles/generating-an-ssh-key/

https://help.github.com/enterprise/2.6/user/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

https://coolestguidesontheplanet.com/install-update-latest-version-git-mac-osx-10-9-mavericks/

https://github.ibm.com/adazarch/depot_tools/blob/master/README.md

git add -> git commit -> git push 

git fetch ->git checkout ---- together this is git pull

git merge is same as svn merge

git clone ssh://nlp.watson.ibm.com/bliuemax.git my_workspace

use rebase instead of merge . rebase has differences in local but merge has it in master branch.

Last login: Mon Aug  1 10:19:09 on console
sanjitas-mbp:~ guptasan$ git --version
git version 2.9.2
sanjitas-mbp:~ guptasan$ which git
/usr/local/bin/git
sanjitas-mbp:~ guptasan$ git clone git@github.ibm.com:mnlp/depot_tools.git
Cloning into 'depot_tools'...
The authenticity of host 'github.ibm.com (169.45.244.167)' can't be established.
ECDSA key fingerprint is SHA256:cGVxKlaCdWCNyfmCkgqP7o+4vukkgZD19RzNIKh6q+M.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'github.ibm.com,169.45.244.167' (ECDSA) to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
sanjitas-mbp:~ guptasan$ ssh-keygen -t rsa -b 4096 -C "guptasan@us.ibm.com"
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/guptasan/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /Users/guptasan/.ssh/id_rsa.
Your public key has been saved in /Users/guptasan/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:GfbPi8EubkZbl+0FvZHKmUheT9fFV6eDJnhtHwMNRMk guptasan@us.ibm.com
The key's randomart image is:
+---[RSA 4096]----+
|           +=+ .+|
|         . .Eo..=|
|        + o = =.=|
|       . = = o.B+|
|        S + +oB.+|
|        ...=o=.o.|
|       . oo.o. . |
|        =. o ..  |
|       +..o .    |
+----[SHA256]-----+
sanjitas-mbp:~ guptasan$ eval "$(ssh-agent -s)"
Agent pid 37192
sanjitas-mbp:~ guptasan$ ssh-add ~/.ssh/id_rsa
Identity added: /Users/guptasan/.ssh/id_rsa (/Users/guptasan/.ssh/id_rsa)
sanjitas-mbp:~ guptasan$ pbcopy < ~/.ssh/id_rsa.pub
sanjitas-mbp:~ guptasan$ pbcopy < ~/.ssh/id_rsa.pub
sanjitas-mbp:~ guptasan$ 