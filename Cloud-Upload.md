# Cloud Upload (ImgBB Integration)

SuperSniperPlus allows you to instantly upload your captures to the cloud and generate shareable links without opening a web browser.

## How to Upload
1. Finish editing your screenshot.
2. Click the **Cloud icon** located in the top Output toolbar.
3. A progress dialog will appear. Uploading typically takes 1 to 3 seconds depending on your connection.

## Link Formats
Once the upload is successful, the app provides a ready-to-copy text block. You can change the format using the dropdown menu:
* **Direct Link (URL):** The raw image link (e.g., `https://i.ibb.co/.../image.png`).
* **HTML (Embed):** `<img src="...">` tag for websites.
* **HTML (Linked):** Clickable image tag.
* **Markdown:** `![Image](url)` format, perfect for GitHub, Reddit, or Discord.
* **BBCode:** `[img]url[/img]` format for traditional forums.

Click **Copy** to send the formatted text to your clipboard, or **Open** to view the image in your default web browser.

## Privacy and API Keys
* **Anonymous Uploads:** By default, images are uploaded anonymously to ImgBB. Anyone with the generated link can view the image. Please avoid uploading sensitive personal data using the default public endpoint.
* **Custom Account Uploads:** If you have an ImgBB account, you can get your personal API Key from [api.imgbb.com](https://api.imgbb.com/). Paste this key into the SuperSniperPlus Settings to link all future uploads directly to your personal ImgBB account, giving you the ability to manage or delete them later.