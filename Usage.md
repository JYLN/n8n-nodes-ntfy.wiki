## Main Fields

### Credentials

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/mainfield_credential.png|alt=Screenshot of n8n credential field]]

Use this field to provide a valid bearer token to the request when necessary. View the [[Credentials]] wiki page to learn how to create an n8n credential with a ntfy token.

### Custom Server

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/mainfield_customserver.png|alt=Screenshot of n8n custom server fields]]

To use a custom server url, check the "Use Custom Server" and enter a valid ntfy server url within the "Server URL" field. If "Use Custom Server" is false (or off), then the notification will be posted to a topic on the [ntfy.sh](https://ntfy.sh) server.

### Topic (Required)

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/mainfield_topic.png|alt=Screenshot of n8n topic field]]

This is the only required field within the node, as the API requires a specific topic to post the notification. 

### Title

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/mainfield_title.png|alt=Screenshot of n8n title field]]

Overrides the title of the notification. If no title is input into the field, the default title will be the topic name.

### Priority

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/mainfield_priority.png|alt=Screenshot of n8n priority field]]

All notifications sent with the ntfy API require a priority. To learn more about the significance and usage of the notification priority, view the [ntfy docs](https://docs.ntfy.sh/publish/#message-priority).

### Emojis/Tags

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/mainfield_emojisandtags.gif|alt=Screen recording of using n8n emojis/tags field]]

The above screen recording shows the emojis/tags field in use. You may add multiple emojis/tags to the notification. To add an emoji and utilize the search functionality of all emojis available through the ntfy API, choose "From list" in the "Mode" dropdown. To add any custom tags, or to add emojis without the search functionality, choose "String" from the "Mode" dropdown. You must add a field for each tag you want to add. Do not separate tags with a comma or any other delimiter when using the "String" mode.

To view the full list of available emojis through the ntfy API, view the [ntfy docs](https://docs.ntfy.sh/emojis).

### Message

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/mainfield_message.png|alt=Screenshot of n8n message field]]

A message is not required, however, the field will be populated with "triggered" by default if no message is provided.