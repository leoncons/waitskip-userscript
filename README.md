# WaitSkip

A Tampermonkey userscript. It fast-forwards client-side download countdowns and marks the likely real download button on pages with decoys.

## Install

1. Install [Tampermonkey](https://www.tampermonkey.net/) in your browser.
2. In Chrome or Edge, open the extensions page, then Tampermonkey's **Details**. Turn on **Allow User Scripts**. Older versions need **Developer mode** instead.
3. Open [`waitskip.user.js`](waitskip.user.js) and copy the whole file.
4. Click the Tampermonkey icon, then **Create a new script**.
5. Replace the template with the copied code and save (Ctrl+S or Cmd+S).
6. Reload any download page that was already open.

To update, paste the new version over the old one and save.

## Use

WaitSkip runs by itself. A small message appears when it skips a timer.

Click the Tampermonkey icon on any page for these commands:

- **Turn off everywhere**
- **Turn off for this site**
- **Hide download finder**
- **Fast-forward this page 60 seconds**, for timers it missed

The first three switch back on from the same menu. Changing one reloads the page.

## Frames and wrapper pages

WaitSkip works when the countdown sits inside an iframe, including one from another site or several levels deep. The timer, its text and its button do not need to share a frame. A minimum time stated in any frame it runs in applies to the whole page.

Ad, CAPTCHA, sign-in, payment and video frames are skipped. **Turn off for this site** also covers the frames inside that site.

## Rules it follows

- If the page states a minimum time, such as "wait at least 30 seconds", WaitSkip leaves the timer and button alone. This check reads English text only.
- It never changes the browser's date or clock, so timestamps the page sends to its server are real.

## Limits

- Countdowns calculated from the clock are not sped up. WaitSkip tries to unlock the button instead, and the site may still refuse.
- A page that counts its own timer ticks could send that count to its server. WaitSkip does not inspect or change requests.
- Waits checked by the site's server still apply.
- CAPTCHAs are left alone.
- If a page counts in one frame and shows the number in another, the timer is not sped up.
- Frames loaded from a `blob:` address usually get a button unlock, not a faster timer.
- A button in a different frame from its timer opens only if the site opens it. WaitSkip does not force it.
- Timers in Web Workers are not sped up. WaitSkip tries to unlock the button instead, and the site may still refuse.
- Login code, session, checkout, exam and sale timers are ignored on purpose.
