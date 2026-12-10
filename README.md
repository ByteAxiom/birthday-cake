# Birthday Cake Gift deployment

`dist/index.html` is the self-contained page to publish at the root of an HTTPS static website. It contains the existing interactive cake and the updated gift sharing controls. No build command is required.

The Sites project ID is saved in `.openai/hosting.json`. The public Site is live at `https://birthday-cake-gift.divinelynx130.chatgpt.site`. Reuse this project ID for updates; do not create another Site.

Gift links store cake settings and compacted photo data in the URL fragment. The app rejects links over 12,000 characters and asks the sender to use fewer photos. “Once per device” is tracked in that browser's local storage; it is not a global single-use guarantee. Microphone access needs HTTPS and visitor permission. The app also offers a tap-to-blow control.
