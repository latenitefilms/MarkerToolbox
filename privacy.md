# Privacy Policy

**Marker Toolbox 2.0.0 for Mac and its Final Cut Pro Workflow Extension**

Updated 22 December 2026

LateNite Films does not collect your notes, prompts or API keys. Marker Toolbox contains no LateNite tracking, analytics, advertising or telemetry. You can create markers without sending your notes to anyone. If you choose a remote AI service, the app sends your request directly to that service.

## What stays on your Mac

The app and Workflow Extension share an App Group container on your Mac. They save preferences there, including the last text comments, custom prompts, provider and model settings, custom server address and permission choices. These can remain after you quit.

When you send markers to Final Cut Pro, the app temporarily stages export files in the shared container. These files can contain marker text, names, timing and drawings. Sent files stay available after you quit until you remove them. Review and remove them in **Staged Exports** once Final Cut Pro no longer needs them. Files you save elsewhere stay wherever you put them.

Marker Toolbox stores API keys you supply in the macOS Keychain, shared by the app and extension. Custom keys are tied to the configured server address. When upgrading from version 1, Marker Toolbox tries once to copy an existing OpenAI key without deleting the original or replacing an existing version 2 key. If macOS requires permission, you can initiate the import in **Settings → AI Providers**.

## Processing without a cloud request

- **Process Locally** parses timecoded text on your Mac. The parser makes no network requests.
- **Apple Intelligence** uses the on-device model on eligible Macs running macOS 26 or later. Marker Toolbox processes the notes on your Mac and does not send them to a cloud AI service in this mode.
- **Manual Copy-Prompt / Paste-JSON** lets you copy the prompt and notes to the clipboard and paste a reply back into Marker Toolbox. Marker Toolbox makes no AI request in this mode. You choose where to paste the text. Any service you use handles it under its own terms. Clipboard history and syncing depend on your Mac and other apps.

## When you choose a cloud provider or a custom server

Use only material you have permission to share. Review client names, contact details and confidential notes before sending. You can remove sensitive details or use **Process Locally** instead.

**Extract with AI** sends the prompt, the notes you entered, timing information such as the frame rate, and model settings to the provider you select so it can return structured markers. The app includes your API key in an authentication header when a key is used. Long notes may be split across several requests. The app does not upload your source video for this feature.

| Your selection | Recipient | Privacy information |
| --- | --- | --- |
| Claude | Anthropic at `api.anthropic.com` | [Anthropic privacy policy](https://www.anthropic.com/legal/privacy) |
| Codex (OpenAI) | OpenAI at `api.openai.com` | [OpenAI privacy policy](https://openai.com/policies/privacy-policy/) |
| Gemini | Google at `generativelanguage.googleapis.com` | [Google privacy policy](https://policies.google.com/privacy) |
| Grok | xAI at `api.x.ai` | [xAI privacy policy](https://spacexsi.com/legal/privacy-policy) |
| Custom OpenAI-compatible | The operator of the server you configure | Check the operator’s privacy policy before connecting. |

**You control each extraction.** Before the first remote extraction for a provider and server address, Marker Toolbox shows the destination and asks you to confirm. Choose **Cancel** to decline or **Send** to allow the request. The app remembers permission for that provider and destination, including the relevant server path for custom endpoints. A new remote destination requires new permission. Later extractions for an approved destination still require you to start them, but the app will not ask again each time.

Custom servers can accept connections without a key. Remote servers require HTTPS. If you configure a local loopback address such as `localhost`, the app sends the request to software running on your Mac without a remote consent prompt. Check whether that software forwards data elsewhere.

**Test Connection** is a separate, optional action. It sends a short built-in test prompt, the chosen model and authentication information to the configured service, even if you have never approved sharing notes. It does not include your notes. The model list in version 2.0 uses built-in choices and custom model IDs. Opening the list makes no request to the provider. API use, including connection tests, may incur charges.

Each service may receive connection information such as your IP address. Its API terms, your account settings and its policies determine how it uses and retains requests. Contact the service to request deletion of information you already sent.

## Withdraw permission and delete data

- **Stop sharing notes.** Cancel a pending request or switch to **Process Locally**. To withdraw a provider’s access, select it in **Settings → AI Providers**, choose **Remove Key** and revoke the key with the provider. For custom servers, select the relevant address and remove any saved key before changing the address. Stop using the endpoint if it accepts requests without a key.
- **Reset remembered permissions.** Removing a key leaves the saved permission in place. To make the app ask again, follow the [shared preferences reset instructions](/uninstall/). This also clears other shared settings. Revoking access cannot recall requests already sent.
- **Clear saved comments.** Close any other Marker Toolbox window or extension, delete the text in the notes editor and close the workspace. Remove staged exports and any files you saved separately if you no longer need them.
- **Remove older data.** The [uninstall guide](/uninstall/) explains how to remove version 1 Keychain items and local app data.

## If you use version 1.5.3

The older app offers local text processing and optional ChatGPT processing with your own OpenAI key. Choosing **Process Comments with ChatGPT** sends the comments and prompt to OpenAI using your key. The version 2 provider picker and first-send confirmation described above apply to version 2 only.

## App distribution, website and support

Apple handles Mac App Store purchases and may process usage, diagnostic and TestFlight feedback data under its own policies. See [App Store privacy](https://www.apple.com/legal/privacy/data/en/app-store/) and [TestFlight privacy](https://www.apple.com/legal/privacy/data/en/test-flight/).

We use GitHub for documentation and public support. Website hosting and content delivery services can receive routine web requests, including your IP address. See the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). GitHub issues and discussions are public. Never include API keys or private client material.

For privacy questions or to request deletion of information you sent directly to LateNite support, email [support@latenitefilms.com](mailto:support@latenitefilms.com).
