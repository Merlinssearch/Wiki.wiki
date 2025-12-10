# Deploy Key Setup for Java-NeoVim Repository

This guide shows how to securely generate a deploy key, configure SSH, and connect to your GitHub repository without affecting existing local changes.

---

## 1. Generate an SSH Deploy Key

```bash
ssh-keygen -t ed25519 -C "deploy-key-java-neovim" -f ~/.ssh/id_rsa_javanvim
```

Files created:

* `~/.ssh/id_rsa_javanvim` → private key (keep secret)
* `~/.ssh/id_rsa_javanvim.pub` → public key (upload to GitHub)

---

## 2. Add the Key to GitHub

1. Open the repo: [https://github.com/Merlinssearch/Java-NeoVim/settings/keys](https://github.com/Merlinssearch/Java-NeoVim/settings/keys)
2. Click **"Add deploy key"**
3. Paste the contents of `~/.ssh/id_rsa_javanvim.pub`
4. Give it a title: `Deploy key for Java-NeoVim`
5. Optional: check **Allow write access** if you want to push
6. Save the key

---

## 3. Start the SSH Agent and Add the Key

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa_javanvim
ssh-add -l  # verify the key is loaded
```

---

## 4. Configure SSH for GitHub

Add to `~/.ssh/config`:

```ssh
Host github-javanvim
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_rsa_javanvim
    AddKeysToAgent yes
    IdentitiesOnly yes
```

---

## 5. Add GitHub to Known Hosts

```bash
ssh-keyscan github.com >> ~/.ssh/known_hosts
chmod 644 ~/.ssh/known_hosts
```

---

## 6. Update Your Local Repository to Use the Deploy Key

```bash
cd /path/to/Java-NeoVim

git remote set-url origin git@github-javanvim:Merlinssearch/Java-NeoVim.git
ssh -T git@github-javanvim
git fetch
```

---

## 7. Configure Git Identity

```bash
git config --global user.name "Maxim Ott"
git config --global user.email "maxim.ott@example.com"
```

---

## 8. Test SSH Connection

```bash
ssh -T git@github-javanvim
```

Expected output:

```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 9. Using Git Normally

```bash
git pull origin main
git add .
git commit -m "Your commit message"
git push origin main
```

---

### Notes

* Keep `~/.ssh/id_rsa_javanvim` private.
* `IdentitiesOnly yes` ensures only this key is used for this repo.
* This setup **does not overwrite or reset local changes**.
