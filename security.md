# In an event of a breach

## Revoke all AWS credentials from AWS console
 - Sign in to the AWS Management Console.
 - Click on Services tab on top left part of the page, search for IAM services and then open it.
 - Click on Rotate your access keys and then click on Manage User Access Keys button.
 - Click on Security credentials tab.
 - Choose Delete next to the access key that you you want to delete.
 
## Revoke all SSH keys in GitHub
 - Sign in to your GitHub account.
 - In the upper right corner of your account page, click your profile photo, then click Settings.
 - In the user settings sidebar, click SSH and GPG keys.
 - Under SSH keys choose Delete next to the access key that you you want to delete.

## Delete compromised repositories from GitHub
 - On GitHub, navigate to the main page of the repository.
 - Under your repository name, click  Settings.
 - Under Danger Zone, click Delete this repository.
 - To verify that you're deleting the correct repository, type the name of the repository you want to delete.
 - Click I understand the consequences, delete this repository.

## Revoke all GitHub tokens
 - In the top right corner of GitHub, click your profile photo, then click Your profile.
 - In the left sidebar, click Developer settings.
 - Click on the organization listed under OAuth Apps.
 - Then click on Revoke all user tokens button. 

## Reinstall your laptop 
 - For MAC use this [instructions](https://support.apple.com/en-us/HT204904) 
 - For Ubuntu 18.04 use this [instructions](https://linuxhint.com/run-ubuntu-18-04-from-usb-stick/)

# Git hooks

## Implement pre-commit hook 

 ## Check for AWS credentials in git

 - Enable git templates:
   ```bash
   git config --global init.templatedir '~/.git-templates'
   ```

 - Create a directory to hold the global hooks:
   ```bash
   mkdir -p ~/.git-templates/hooks
   ```

 - Create `pre-commit` hook in ~/.git-templates/hooks
```bash
curl -L -o ~/.git-templates/hooks/pre-commit https://raw.githubusercontent.com/kikitux/safe-git/master/pre-commit
```
- Make sure the hook is executable.
```bash
chmod a+x ~/.git-templates/hooks/pre-commit
```

# Checking repositories 
 - Execute below commands: 
```
mkdir catch-aws
cd catch-aws
git init
echo 'AKIAAAAAAAAAAAAAAAAA' | tee bad.txt
git add bad.txt
git commit -m "test"
```
This should fail to commit, and you should see a message like this:

```
$ git commit -m "test"
err: commit include regex for AWS
bad.txt:AKIAAAAAAAAAAAAAAAAA
use git rm to remove files and avoid commiting your creds

git rm --cached bad.txt
```

## Implement trufflehog 
 ## Check AWS creds on local repo

To check for AWS creds manually, on a git repo, you can use.

```
git grep -E "(A3T[A-Z0-9]|AKIA|AGPA|AIDA|AROA|AIPA|ANPA|ANVA|ASIA)[A-Z0-9]{16}" $(git rev-list --all)
```

## truffleHog

truffleHog is a tool that check for AWS and other credentials.


### How to install

```
pip install truffleHog
```

### Scan local repo

```
trufflehog --regex --entropy false --rules <(curl -sL https://raw.githubusercontent.com/kikitux/safe-git/master/regexes.json) .
```

### Scan remote repo

```
trufflehog --regex --entropy false --rules <(curl -sL https://raw.githubusercontent.com/kikitux/safe-git/master/regexes.json) http://github.com/user/repo
```