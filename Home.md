[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/ntfy.sh x n8n.png|alt=ntfy x n8n banner]]

# Welcome to the n8n-nodes-ntfy wiki!

Within this wiki, you will find documentation on how to use this node within n8n, including what each of the fields do and how to utilize n8n credentials with this node.

## About ntfy

**ntfy** (pronounced _notify_) is a simple HTTP-based [pub-sub](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) notification service. It allows you to send notifications to your phone or desktop via scripts from any computer, and/or using a REST API. It's infinitely flexible, and [100% free software](https://ntfy.sh/#free-software). To learn more, view the [ntfy docs](https://docs.ntfy.sh).

## About this n8n community node

This node uses the ["Publish as JSON"](https://docs.ntfy.sh/publish/#publish-as-json) method of the ntfy API to publish notifications.

### Features

This node utilizes all basic features of the ntfy API with some added QoL benefits including:

- Credential Management
  - Utilizes the built-in n8n credential manager to use ntfy credentials when necessary. For help with creating and using credentials with this node, view the [[Credentials|credentials]] page of this wiki.
- Custom Server URL
  - Allows posting notifications to another ntfy server (like a self-hosted server).
- Select from a list of available emoji tags
  - Utilizes built-in n8n resource locating methods to search through the list of available emoji tags from ntfy. View the full list of available emojis on the [ntfy docs](https://docs.ntfy.sh/emojis/).

To learn more about these features, visit the [[Usage]] page of the wiki.

## 🤝 Contributions

Contributions are welcome! If you notice an issue/bug or have a suggestion of a feature for the ntfy node, [open an issue](https://github.com/JYLN/n8n-nodes-ntfy/issues/new/choose).