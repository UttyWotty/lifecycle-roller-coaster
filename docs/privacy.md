# Privacy

What the app keeps, what it sends and to whom. This moved here from the README.

Life stories can be personal, so the app is built to hold on to as little as possible.

- Nothing leaves your browser until you press Generate. The page tells you this before you do.
- In `anthropic` mode, pressing Generate sends your story to the Anthropic API. Anthropic's own data policies apply to that request.
- The app has no database of stories and no accounts. Your own rides (their events, chapters, report and look) are saved in your browser on this device only, up to 12 of them, so they are still there when you come back. The story text you typed is never saved; **Start over** deletes the open ride and **Delete** in My rides removes any of them. Sample lives are never saved.
- On the public site, a small counter store keeps how many readings each visitor started this hour and day, and the day's total spend. A visitor is a keyed one-way hash of their network address, never the address itself, and every counter deletes itself within two days.
- The public site counts page views with Vercel Web Analytics: which page was opened, the country, browser and device type. It uses no cookies and identifies no one. Before anything is sent, the address is cut down to the site and page, so the ride in a shared link (after "#") never reaches Vercel. Nothing is counted in previews or local runs.
- The server never logs story content, only error codes and token counts.
- Images are created on your device and are never uploaded. They contain titles, dates and markers, but not descriptions or your story.
- Nothing is ever shared unless you choose to share it. A share link packs the ride into the part of the link after "#", which browsers never send to a server, so shared rides are not stored anywhere. It holds event titles, dates, feelings, sizes, categories, chapter names, the title and the look. Descriptions, the life report and your story are never put in a link.
