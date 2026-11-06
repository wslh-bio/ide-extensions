# ide-extensions

These files can be placed in /etc/ on Linux to manage allowed extensions for VS Code and Kiro.  The format is default-deny, so any extension you want to add must either be listed by extension name, or the publisher. To find the actual publisher name, it's buried in several clicks of course. 
* Click the extension and look for the "Resources" section in the details
* Look for the "Marketplace" link to click
* Once the Marketplace page opens use CTRL+F to search for the word "Publisher"
* The Publisher value will work to allow all plugins by that publisher
* There is an "Installation" field at the top of the page listing the plugin by name if you only want to whitelist the single plugin.

## Layout

- `vscode/policy.json` — VS Code extension allowlist.
- `kiro/policy.json` — Kiro extension allowlist.

## Linux deployment

```bash
# Clone the repository as a normal user into a temporary location
git clone git@github.com:wslh-bio/ide-extensions.git /tmp/ide-extensions

# With sudo, create parent directories under /etc/ if they don't already exist
sudo install -d -o root -g root -m 0755 /etc/vscode /etc/kiro

# Again with sudo, move the IDE policies into place
sudo mv /tmp/ide-extensions/vscode/policy.json /etc/vscode
sudo mv /tmp/ide-extensions/kiro/policy.json /etc/kiro

# Clean up the remaining temporary repository files
rm -rf /tmp/ide-extensions

# Set root ownership and restrict write permissions on the installed directories
sudo chown -R root:root /etc/vscode /etc/kiro
sudo chmod -R go-w /etc/vscode /etc/kiro
```

Obviously, keep the repository and policy directories writable only by administrators.
Restart Kiro and VS Code after changing its registry policy.

## Documentation

- [Kiro extension registry policies](https://kiro.dev/docs/ide/editor/extension-registry/)
- [VS Code extension management](https://code.visualstudio.com/docs/enterprise/extensions)
- [VS Code enterprise policies](https://code.visualstudio.com/docs/enterprise/policies)

