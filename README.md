# Widewake

Compare ChatGPT, Gemini, Manus and Claude side by side on Windows. Send one prompt with shared files, follow up with individual providers and see how long each answer took.

**[Download Widewake for Windows](https://github.com/Luvz2Spo0dge/Widewake/releases/latest)**

## First launch

1. Download **Widewake-2-Windows.zip** from the release assets, extract it and open **Widewake.exe**. The standalone **Widewake.exe** also works. GitHub's automatically generated source archives contain only this repository's documentation.
2. Open **API keys** and enter your own provider credentials. An API [application programming interface] account can be billed separately from a chat subscription. Model access and availability depend on the provider and account.
3. Select the providers and effort level. Use **Preview** to review the prompt and prepared files before sending. Each selected service receives the material you confirm.

Requires 64-bit Windows with .NET Framework 4.8. Windows may show an unknown publisher warning because the executable does not have an Authenticode certificate.

## Answers and exports

Timers run independently. Each stops when that request returns, fails or is cancelled. History keeps recorded timings. Older chats have no recorded timings.

Choose **Export** or press **Ctrl+Shift+E**. Select the providers, the whole conversation or the latest reply from each. Choose **PDF**, **Markdown**, **HTML** or **All three**. PDF uses a local installation of Microsoft Edge or Chrome. Keep the image folder beside a Markdown file. HTML works offline. Illustrations are exported as static images. Use **Load image** for linked Manus images before exporting.

## Privacy

Conversations, filenames and responses are saved as plain text in **Documents** under **Widewake**. Your Windows sync settings may back this folder up to a cloud service. Review exported content before sharing. Saved provider keys are encrypted for your Windows user account. Use **History** to reopen previous conversations, including compatible Relay history.

## Updates

Widewake checks GitHub Releases at launch and every four hours while open. Automatic downloads are enabled by default. You can turn off automatic checks and downloads separately under **Updates**. Choose **Update and restart** when ready. No update service runs after you close Widewake.

The app verifies a signed update manifest and the downloaded executable before launching a new version. The **Widewake.update** asset is for the app. You do not have to open it.

This repository distributes Windows releases and documentation. Provider trademarks belong to their respective owners. See [provider icon credits](Marks-license.txt).
