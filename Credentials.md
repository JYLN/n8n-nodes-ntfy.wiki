Credentials are not required for the operation of this node. However, premium features and/or self-hosted servers may require authentication for posting notifications to topics within an ntfy server.

This page contains step-by-step instructions on creating an access (bearer) token within ntfy, then adding this token within n8n to use within the credential field of the node.

**NOTE:** If you are using the default ntfy.sh server or another server without premium features and do not plan on using servers that require credentials at any point, I suggest to not create a credential, as once an n8n credential exists, there is no clearing or defaulting the credential dropdown within individual node. One workaround (and likely the easiest workaround) is to create a blank credential by following [[Step 4|credentials#step-4-create-the-n8n-credential]] of this wiki page, but instead of pasting a ntfy access token, simply enter a `space` and then save the credential. See [issue #1](../../issues/1) for updates regarding this inconvenience.

## Step 1: Login to ntfy server

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/creds_ntfysignin.png|alt=Screenshot of ntfy signin]]

## Step 2: Access your account settings in the sidebar

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/creds_ntfysidebar.png|alt=Screenshot of ntfy sidebar]]

## Step 3: Create an access token to use within n8n

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/creds_ntfyaccesstoken.png|alt=Screenshot of ntfy access token section]]

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/creds_ntfyaccesstokencreation.png|alt=Screenshot of ntfy access token dialog]]

1. Scroll to the "Access tokens" section of the account dashboard, then click "Create Access Token"
2. In the "Create access token" dialog, set the label so it is easily recognizable within the account dashboard, set the token expiration, then click "Create token"
3. Copy the token to place within n8n

## Step 4: Create the n8n credential

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/creds_n8naddcreds.png|alt=Screenshot of n8n add credentials button]]

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/creds_n8naddcredsdialog.png|alt=Screenshot of n8n add credentials dialog]]

[[https://github.com/JYLN/n8n-nodes-ntfy/blob/main/.docs/creds_n8naddtoken.png|alt=Screenshot of n8n add token]]

1. Within n8n, in the sidebar, click "Credentials", then "Add Credential"
2. In the dialog, search for "NTFY API", then click "Continue"
3. In the second dialog, paste the token that was copied, rename the credential (if preferred), then click "Save"

After following these steps, you may start using this token within the node. For more information regarding managing n8n credentials, visit the [n8n docs](https://docs.n8n.io/credentials/).