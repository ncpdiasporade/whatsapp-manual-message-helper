# Manual WhatsApp Message Helper

A small, privacy-friendly browser tool that opens one WhatsApp Web chat at a time with a prefilled message.

On mobile, the default `wa.me` link opens an installed WhatsApp application. If both WhatsApp and WhatsApp Business are installed, the phone may ask which app should handle the link. WhatsApp Web remains available as an explicit desktop option.

The tool **never sends messages automatically**. The user must review the recipient and message and click WhatsApp's own **Send** button. A configurable cooldown (minimum 60 seconds) must complete before the next chat can be opened.

## Use it

Open the GitHub Pages site, enter phone numbers one per line, enter the message, and press **Start / Reset**. For each recipient:

1. Click **Open current chat**.
2. Verify the recipient and message in WhatsApp Web.
3. Click **Send** yourself if the recipient has consented to receive the message.
4. Return to the helper and click **I handled this chat — start cooldown**.

## Privacy

All data stays in the current browser page. The project has no server, analytics, tracking, database, or contact upload.

## Responsible use

- Contact only people who have consented to receive the message.
- Do not use the tool for spam, unsolicited advertising, harassment, or attempts to evade platform safeguards.
- A delay cannot guarantee that WhatsApp will not limit an account.
- Follow WhatsApp's Terms of Service and applicable privacy and communications laws.

This project is independent and is not affiliated with, endorsed by, or sponsored by WhatsApp or Meta.

## Development

This is a static project. Open `index.html` directly or serve the directory with any static web server.

## License

MIT License. See [LICENSE](LICENSE).
