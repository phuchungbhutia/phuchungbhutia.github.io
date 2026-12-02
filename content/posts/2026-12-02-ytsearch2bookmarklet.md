---
title: "Turning YouTube Search Results into a Permanent Playlist with a One-Click Bookmarklet"
date: "2026-12-02"
categories: ["Automation", "Web Development"]
tags: ["javascript", "youtube", "bookmarklet", "productivity"]
description: "A reliable one-click bookmarklet workflow to save YouTube search results directly to a permanent playlist by automating the native queue."
---
# Turning YouTube Search Results into a Permanent Playlist with a One-Click Bookmarklet

YouTube still has no native "Save all search results to playlist" button. If you research a topic, collect tutorials, or curate a study list from a search query, clicking the three-dot menu on 50 separate videos is tedious.

Getting a reliable one-click workflow took a few iterations because YouTube silently broke the classic `watch_videos` URL shortcut. Here is how the solution evolved from a broken URL hack into a working DOM-automation bookmarklet, followed by the exact code and setup steps.

## How We Got Here: Why the Old Tricks Break

When trying to automate playlist creation in the browser without external API keys or extensions, three roadblocks show up immediately:

- **Outdated DOM Selectors (`a#video-title`):** Older scripts looked for `a#video-title` links. YouTube's Polymer-based frontend regularly changes element IDs and lazy-loads attributes, returning empty lists unless you target the actual video card containers (`ytd-video-renderer`).
- **Lazy-Loaded Pagination (~20 Videos at a Time):** A standard YouTube search page only renders the first 20 or so results in the HTML. Grabbing links without scrolling the page first caps your list at 20 videos instead of 50.
- **The Dead `watch_videos` Endpoint:** For years, appending up to 50 video IDs to `https://www.youtube.com/watch_videos?video_ids=ID1,ID2` opened an anonymous playlist. Today, YouTube strips the **Save playlist** button from that temporary "Untitled List" view and often blocks playback entirely with a "YouTube is not currently available on this device" error.

### The Fix: Automating YouTube's Native Queue

Instead of redirecting to a crippled URL, the working bookmarklet stays right on the search results page. It scrolls down to force YouTube to load 50 results, copies your exact search query to your clipboard, and programmatically clicks the **three-dot menu** and then **Add to queue** on each video card. Because YouTube's native bottom-right **Queue** still has a real **Save** button, you can convert all 50 queued videos into a named, permanent playlist in two clicks.

## Step 1: Create the Bookmarklet

You do not need any browser extensions, Python scripts, or Google Cloud API credentials. Everything runs inside a standard browser bookmark on Chrome, Brave, Edge, or Firefox.

1. **Show your Bookmarks Bar:** Press `Ctrl + Shift + B` on Windows and Linux (or `Cmd + Shift + B` on macOS).
2. **Add a New Bookmark:** Right-click an empty spot on the bookmarks bar and choose **Add page...** (Chrome, Brave, Edge) or **Add Bookmark...** (Firefox).
3. **Name the Bookmark:** Type something short like `YT Search to Queue`.
4. **Paste the Script into the URL Field:** Copy the single-line JavaScript snippet below and paste it directly into the **URL** (or **Location**) box, then click **Save**.

```javascript
javascript:(async()=>{const q=new URLSearchParams(location.search).get('search_query')||'YT Search';try{await navigator.clipboard.writeText(q);}catch(e){}for(let i=0;i<8;i++){if(document.querySelectorAll('ytd-video-renderer').length>=50)break;window.scrollBy(0,3000);await new Promise(r=>setTimeout(r,800));}const cards=[...document.querySelectorAll('ytd-video-renderer')].slice(0,50);for(const c of cards){const btn=c.querySelector('#menu button, ytd-menu-renderer button');if(btn){btn.click();await new Promise(r=>setTimeout(r,150));const item=[...document.querySelectorAll('ytd-menu-service-item-renderer')].find(el=>/queue/i.test(el.textContent));if(item){item.click();await new Promise(r=>setTimeout(r,150));}}}alert('Queued '+cards.length+' videos. Click Expand on the miniplayer, then click Save.');})();
```

## Step 2: Run It on a YouTube Search

1. Go to YouTube and search for your topic (for example, `RAG vs AI Agents`).
2. Once the search results appear, click your **YT Search to Queue** bookmark once.
3. **Leave the tab alone for about 15 to 20 seconds.** You will see the page automatically scroll down to load 50 videos, and then rapidly open and close the three-dot menu on each result as it adds them to your bottom-right miniplayer queue.
4. When finished, a browser pop-up will confirm: `Queued 50 videos. Click Expand on the miniplayer, then click Save.` Click **OK**.

## Step 3: Save the Queue as a Named Playlist

Because the bookmarklet already copied your search query to your clipboard in the background, naming the playlist takes seconds:

1. Look at the miniplayer in the bottom-right corner of your screen and click the **Expand** icon (the diagonal expand arrows or upward chevron on the miniplayer bar) to open the full queue panel.
2. At the top of the queue panel on the right, click **Save**.
3. In the pop-up menu, select **+ Create new playlist**.
4. Click inside the **Name** field and press `Ctrl + V` (`Cmd + V` on macOS) to paste your exact search keyword as the playlist title.
5. Set your preferred visibility (**Private**, **Unlisted**, or **Public**) and click **Create**.

Your new playlist is now permanently saved under **You** and then **Playlists** in YouTube's left sidebar.

## How the Script Works Under the Hood

If you want to customize how many videos it grabs or adjust the timing for a slower internet connection, here is the formatted version of the exact same code:

```javascript
(async () => {
  // 1. Grab the search query from the URL and copy it to clipboard
  const q = new URLSearchParams(location.search).get('search_query') || 'YT Search';
  try {
    await navigator.clipboard.writeText(q);
  } catch (e) {}

  // 2. Auto-scroll up to 8 times until at least 50 video cards are loaded in the DOM
  for (let i = 0; i < 8; i++) {
    if (document.querySelectorAll('ytd-video-renderer').length >= 50) break;
    window.scrollBy(0, 3000);
    await new Promise(r => setTimeout(r, 800));
  }

  // 3. Slice the first 50 video cards on the page
  const cards = [...document.querySelectorAll('ytd-video-renderer')].slice(0, 50);

  // 4. Open each card's three-dot menu and click the "Add to queue" option
  for (const c of cards) {
    const btn = c.querySelector('#menu button, ytd-menu-renderer button');
    if (btn) {
      btn.click();
      await new Promise(r => setTimeout(r, 150)); // Wait for dropdown menu to render

      const item = [...document.querySelectorAll('ytd-menu-service-item-renderer')]
        .find(el => /queue/i.test(el.textContent));

      if (item) {
        item.click();
        await new Promise(r => setTimeout(r, 150)); // Wait for queue action to register
      }
    }
  }

  // 5. Notify the user when finished
  alert('Queued ' + cards.length + ' videos. Click Expand on the miniplayer, then click Save.');
})();
```

### Quick Troubleshooting and Tweaks

- **Running from the Developer Console instead of a Bookmark:** If you ever test this directly inside Chrome or Brave's Developer Console (`Ctrl + Shift + J`), type `allow pasting` and press **Enter** first. Chromium browsers block pasted scripts by default until you unlock the console.
- **Slow Connection or Missing Videos:** If your connection takes longer to load search results or dropdown menus, increase the `800` ms scroll wait to `1200`, or bump the two `150` ms menu delays up to `250`.
- **Grabbing More Than 50 Videos:** Change both instances of `50` in the script to `100` (and increase the scroll loop `i < 8` to `i < 15`) if you want a larger batch. Keep in mind that larger queues take proportionally longer to click through (approximately 0.3 seconds per video).

## References
YouTube Help: Create and edit playlists
https://support.google.com/youtube/answer/2801888
