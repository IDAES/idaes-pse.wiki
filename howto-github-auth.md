## How To Set Up GitHub Authentication on Linux (Ubuntu) with Git Credential Manager (GCM)

_Instructions by [@andrewlee94](https://github.com/andrewlee94)_

1. Set up 2-Factor Authentication (2FA) for GitHub (if not already)
1. Create a `gpg` UID and key-pair on your system (run `gpg --gen-key`, then follow the prompts)
1. Configure `pass`: `pass init <gpg-id>`
1. Install `gcm` (Git Credential Manager) following [these steps](https://github.com/git-ecosystem/git-credential-manager/blob/release/docs/install.md)
1. Configure `git` and `gcm` to use `gpg` as the password manager
  ```
  git config --global credential.credentialStore gpg
  ```
1. Next time you do a `git` action that requires authentication, you should be sent to a webpage to login and authenticate
1. Once you do this, your credentials should be stored (i.e. subsequent operations requiring authentication will use the stored credentials and you won't be asked to login again)