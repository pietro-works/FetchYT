<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/hero-dark-still.webp">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero-light-still.webp">
  <source media="(prefers-color-scheme: dark)" type="image/avif" srcset="assets/hero-dark.avif">
  <source type="image/avif" srcset="assets/hero-light.avif">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark-still.webp">
  <img src="assets/hero-light-still.webp" width="100%" alt="Link in. Title out. The first line gets selected and the second types itself underneath.">
</picture>
</p>

FetchYT is a small Chrome extension.<br>
Select a YouTube link and it copies the video's title and channel.

[Install](#install) &nbsp;·&nbsp; By [Pietro Impagliazzo](https://pietro.works)

<br>

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="assets/t-how-dark.svg"><img src="assets/t-how-light.svg" alt="Select, click, paste"></picture></h3>

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/credit-still.webp">
  <source type="image/avif" srcset="assets/credit.avif">
  <img src="assets/credit-still.webp" width="100%" alt="A YouTube link in a list of videos to credit. It is selected, right-clicked, and Get YouTube Info is chosen. The title and the author are then pasted on the lines below.">
</picture>
</p>

Crediting a video means opening it, copying the title, going back for the channel name. This does both from the page where you found the link, and the video never has to load.

What lands on your clipboard is two lines:

```text
🎵 Title: Me at the zoo
👤 Author: jawed
```

<br>

<h3><picture><source media="(prefers-color-scheme: dark)" srcset="assets/t-quiet-dark.svg"><img src="assets/t-quiet-light.svg" alt="What it won't tell you"></picture></h3>

There is no popup, so nothing confirms the copy. Paste to find out. If the link is wrong or the video is private, your clipboard just stays as it was.

Select the address as text, starting from `http`. Right-clicking a linked word doesn't count, because the extension only sees what you've highlighted.

<br>

<h3 id="install"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/t-install-dark.svg"><img src="assets/t-install-light.svg" alt="Install"></picture></h3>

```bash
git clone https://github.com/pietro-works/FetchYT.git
```

No git? Use **Download ZIP** under the green Code button. Chrome runs the extension from that folder, so leave it where it is.

Open `chrome://extensions`, switch on Developer mode, press **Load unpacked** and pick the folder.

The link you select goes to YouTube's public [oEmbed](https://oembed.com/) address, which answers with the title and channel. It happens only when you click the menu item, and it needs no account or key.

A small tool from 2025. [MIT licensed](LICENSE).

<br>

<div align="center">
<a href="https://pietro.works"><img src="assets/pietro.webp" width="80" height="80" alt="Pietro Impagliazzo"></a>
<br>
<a href="https://pietro.works">Pietro Impagliazzo</a>
<br>
<sub><a href="mailto:amazing@pietro.works">amazing@pietro.works</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/pietro-works/">LinkedIn</a></sub>
<br>
<sub>Wrocław, Poland &nbsp;·&nbsp; <a href="https://pietro.works/cv/">CV</a> &nbsp;·&nbsp; <a href="https://pietro.works/in/design-automation/">Design automation</a></sub>
</div>
