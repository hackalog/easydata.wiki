1. If you don't have one already, create a `.ssh` directory in your home directory:
   ```
    mkdir ~/.ssh
   ```
1. Create a new keypair in `~/.ssh/config` [following these instructions](https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

1. Add this to your `~/.ssh/config`
   ```
   Host github.com
       IdentityFile ~/.ssh/my_file.key
   ```
1. [Add your SSH key to your GitHub account](https://docs.github.com/en/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account) or [Add your SSH key to your GitLab account](https://docs.gitlab.com/ee/ssh/)

## Using different credentials for different repos

If you're like me, you have different work and play accounts with github. (If using gitlab, replace `github.com` with `gitlab.com` in the instructions below).
Note, these instructions are **intended for use in MacOS**. If you use Linux or Windows, it will be similar, but
different.

Start by checking out the repo. You will probably need to use HTTPS and username/password auth for this part:

    git clone https://github.com/hackalog/repo-name.git

Now change the upstream origin to use SSH authentication:

    cd repo-name/
    git remote set-url origin git@github.com:hackalog/repo-name.git

Set the local credentials to match the username you wish to use, and also set
the correct SSH key file (the one you created above)

    git config user.name "Your Name"
    git config user.email "youremail@example.com"
    git config core.sshCommand "ssh -i /Users/$USER/.ssh/id_rsa.github"

Add the credentials to the MacOS key store:

    ssh-add -K /Users/$USER/.ssh/id_rsa.github

Test that SSH how identifies the correct user account (without a password)

    ssh -i /Users/$USER/.ssh/id_rsa.github git@github.com

And finally, check that it all works:

    git fetch origin

## Troubleshooting: Take off and nuke it from orbit
If you can't convince MacOS to use the right identity, your old identity is probably still cached. 
Take some advice from [Aliens](https://mygeekwisdom.com/2014/09/27/i-say-we-take-off-and-nuke-the-entire-site-from-orbit-its-the-only-way-to-be-sure/) and do a:

    ssh-add -D
    ssh-add -K /Users/$USER/.ssh/id_rsa.github

