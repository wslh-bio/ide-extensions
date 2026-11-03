# ide-extensions

Centrally managed extension policies for VS Code and Kiro.

## Layout

- `vscode/policy.json` — VS Code extension allowlist and update policies.
- `kiro/policy.json` — Kiro extension registry configuration.

## Linux deployment

sudo -E git clone git@github.com:wslh-bio/ide-extensions.git /etc/ide-extensions
sudo chown -R root:root /etc/ide-extensions
sudo chmod -R go-w /etc/ide-extensions

sudo install -d -o root -g root -m 0755 /etc/vscode /etc/kiro
sudo ln -s /etc/ide-extensions/vscode/policy.json /etc/vscode/policy.json
sudo ln -s /etc/ide-extensions/kiro/policy.json /etc/kiro/policy.json

Keep the repository and policy directories writable only by administrators.
Deploy reviewed revisions and verify policy enforcement after updates.

Restart Kiro after changing its registry policy. Kiro documents
`ExtensionGalleryServiceUrl`; do not assume it supports VS Code policy
keys unchanged.

## Documentation

- [Kiro extension registry policies](https://kiro.dev/docs/ide/editor/extension-registry/)
- [VS Code extension management](https://code.visualstudio.com/docs/enterprise/extensions)
- [VS Code enterprise policies](https://code.visualstudio.com/docs/enterprise/policies)

