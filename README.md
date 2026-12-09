# Experiment Balboa

Balboa's training and demo sandbox for Pendo. Balboa team members edit the front end with Claude, and the site sends data only to Balboa's dedicated Pendo instance, **Balboa Partner Sub** (not client data, and not available to Pendo employees).

**Live site:** https://brianrochebalboa.github.io/experiment_balboa/

## Pages

| Left nav | Route | What it shows |
|---|---|---|
| Your home | `#home` | Signed-in visitor, account switcher, "Read more" cards inside two shadow DOM layers |
| Explore Balboa | `#explore` | Public page for anonymous visitors, with a quote form and offerings |
| Cookie Consent (Demo) | `#consent` | How a consent banner passes the visitor's choice to Pendo |
| CSP Lab (Demo) | `#csp` | How a strict vs broad Content Security Policy changes what Pendo can do |

## Track events
Everything about track events: how to fire your own with `pendo.track()` (no coding experience needed), and the events this site already sends.

You'll type one line into the browser, and Pendo records it as a track event in the Balboa Partner Sub.

### What a track event is
A track event is a named action you tell Pendo about, plus optional details called **properties**.

```
pendo.track('Event Name', { "property": "value" });
```
- `'Event Name'` is the name of the action, in single quotes.
- `{ "property": "value" }` is the details, written as JSON (explained in Step 3).

### Step 1: Get set up
1. Open the live site in Chrome and sign in with your name. Your visitor ID becomes `balboa-your-name`, so your events stay separate from your teammates'.
2. Open the Console: press **Cmd + Option + J** on a Mac or **Ctrl + Shift + J** on Windows.
3. The first time you paste into the Console, Chrome may show a warning and block the paste. Type `allow pasting` and press Enter, then paste again.
4. Turn on Pendo's debugger. Paste this line and press Enter:
   ```
   pendo.enableDebugging()
   ```
   A Pendo panel opens on the page. Its **Events** tab shows each event as it's sent.

### Step 2: Fire your first event (no properties)
Paste this and press Enter:
```
pendo.track('Practice Event Fired');
```
Look in the debugger's Events tab. You should see `Practice Event Fired`.

### Step 3: Add properties with JSON
Properties describe the event. They're written in **JSON**, a simple way to list details as pairs of a label (the **key**) and its **value**.

```
{
  "buttonName": "Get a quote",
  "teamSize": 25,
  "isTrial": true
}
```

The rules of JSON:
| Rule | Right | Wrong |
|---|---|---|
| Wrap everything in curly braces | `{ "plan": "Pro" }` | `"plan": "Pro"` |
| Keys always go in double quotes | `"plan"` | `plan` or `'plan'` |
| Text values go in double quotes | `"Pro"` | `Pro` |
| Numbers have no quotes | `25` | `"25"` (works, but becomes text) |
| true and false have no quotes, in lowercase | `true` | `"true"` or `True` |
| A colon goes between key and value | `"plan": "Pro"` | `"plan" = "Pro"` |
| A comma goes between pairs, but not after the last one | `{ "a": 1, "b": 2 }` | `{ "a": 1, "b": 2, }` (the Console lets this slide, but real JSON doesn't) |
| Use straight quotes only | `"Pro"` | `“Pro”` (curly quotes from Word, Slack or email) |

Now put it together. The event name goes first, then a comma, then the JSON:
```
pendo.track('Quote Button Clicked', { "buttonName": "Get a quote", "teamSize": 25, "isTrial": true });
```

### A template to copy
Change the parts in CAPITALS, then paste it into the Console:
```
pendo.track('EVENT NAME HERE', { "KEY ONE": "TEXT VALUE", "KEY TWO": 123, "KEY THREE": true });
```

**See the size as you go.** This site also has `balboaTrack()`. It works exactly like `pendo.track()`, but it first prints the properties and their size in bytes in the Console, and warns you if they're too big for Pendo:
```
balboaTrack('Quote Button Clicked', { "buttonName": "Get a quote", "teamSize": 25 });
```

### Rules for good track events
- **Event names:** use Title Case and keep them stable, for example `Quote Button Clicked`. Changing a name later creates a new event in Pendo.
- **Property values:** text, numbers, or true/false only. Don't put lists `[ ]` or braces `{ }` inside a value.
- **Keep it small:** keep all properties well under 512 bytes. Pendo rejects larger ones with "event properties JSON too large".
- **No personal data:** no names, emails, phone numbers or zip codes, especially for anonymous visitors on Explore Balboa.
- **No long URLs:** send a short label like `"linkType": "Partner page"` instead.

### Step 4: Check it worked
1. **Right away:** the debugger's Events tab lists the event with its properties.
2. **In Pendo:** open the Balboa Partner Sub and go to Track Events. New events can take a while to show up, so check back later if yours isn't there yet.

### When something goes wrong
| What you see | What it means | How to fix it |
|---|---|---|
| `Uncaught SyntaxError: Unexpected string` | A comma is missing between two pairs | Add a comma between each `"key": value` pair |
| `Uncaught SyntaxError: Invalid or unexpected token` | A quote is missing, or curly quotes `“ ”` got pasted in | Check every key and text value has two straight double quotes. Retype quotes in the Console if you copied from Word, Slack or email |
| `Uncaught SyntaxError: Unexpected token ')'` | A closing curly brace `}` is missing | End the properties with `}` before the closing `)` |
| `Uncaught ReferenceError: pendo is not defined` | Pendo didn't load | Reload the page. If it still fails, turn off your ad blocker for this site |
| A warning that properties are too large | Over Pendo's size limit | Remove properties or shorten the values. `balboaTrack()` shows the size |
| Nothing in the Events tab | The debugger isn't open, or the line didn't run | Run `pendo.enableDebugging()` again, then re-run your line |

### Practice exercises
1. Fire `Practice Event Fired` with no properties.
2. Fire `Quote Button Clicked` with three properties: one text, one number, one true/false.
3. Break it on purpose: leave out a comma, read the error, then fix it.
4. Open **Explore Balboa** while logged out and fire an event as an anonymous visitor. Then sign in. When anonymous visitor tracking is on for the subscription, Pendo links that earlier activity to you.
5. For teammates who edit the site, a size-limit exercise: in `index.html`, find the "EXERCISE" note in `handleReadMore`, add `destinationPath: link`, then click **Become a Balboa partner** on Your home to see the "event properties JSON too large" error.

When you're done, use Account > Log out to reset your session.

### Track events this site already sends
The site's buttons and pages send these events on their own. Look for them in the debugger as you click around, and use them as examples of good names and properties.


| Event | Page | Properties |
|---|---|---|
| Home Read More Click | Home | cardTitle, linkType, sourcePage |
| Page Feedback Click | Home | rating, sourcePage |
| Account Switched | Home | accountType, accountName |
| Anonymous Visitor Signed In | Any | reason, page |
| Explore Quote Started | Explore | coverageFor, teamSize, sourcePage |
| Explore Quote Path Selected | Explore | path, coverageFor, sourcePage |
| Explore Offering Click | Explore | offering, section, sourcePage |
| Explore CTA Click | Explore | cta, sourcePage |
| Explore Announcement Viewed / Dismissed | Explore | sourcePage |
| Cookie Consent Updated | Cookie Consent | action, categories, consentSource, consentModel, sourcePage |
| Consent Test Event | Cookie Consent | categories, sourcePage |
| CSP Lab Policy Tested | CSP Lab | policy (preset name only), blockedCount, featureCount, sourcePage |
| CSP Lab Ping | csp-lab.html | policy |

## Cookie Consent demo
The page passes the visitor's choice to Pendo as consent categories: `cookieConsentTiers` on `pendo.initialize()`, then `pendo.updateCookieConsentTiers()` when the choice changes.

**Presenter controls** (top of the page, change them live):
- **Banner reach:** this page only, or the whole site. On "This page only", the other pages track as usual.
- **Consent source:** a simulated third-party CMP (same JavaScript globals as a OneTrust install), or the client's own banner.
- **Consent model:** opt-in (Pendo starts with strictly necessary only) or opt-out (everything on until the visitor says no).

**A quick demo:**
1. Open Cookie Consent. The banner appears and the status panel shows the visitor as opted out.
2. Click **Accept all**, then **Reject all**. Watch the categories change and the event log show each call to Pendo.
3. Click **Send test track event** while opted out to show that Pendo won't record it.
4. Switch the consent source to show both banner styles. Switching clears the saved choice, so the banner returns.

**Pendo setup still needed.** Until a subscription admin turns on cookie consent for the app, Pendo ignores the categories and tracks as usual. The page has the full checklist:
- Turn cookie consent on and keep the default category IDs (`strictlyNecessary`, `functional`, `performance`, `targeting`).
- Set Strictly necessary to "Don't track visitors".
- Turn on "Content for untracked visitors" (needs Guides Pro and Web SDK 2.325.0+).
- Build one Everyone-segment badge guide on `#consent-help-badge`, with opted-out delivery turned on.

## CSP Lab demo
Four columns run Pendo under different policies at once: **No CSP, Broad, Strict, Locked down**. A matrix shows which of 13 Pendo features work under each one and which directive blocks each feature.

| Policy | Features that work | Main losses |
|---|---|---|
| No CSP | 13 of 13 | None |
| Broad | 12 of 13 | Guide videos (needs each video provider's host) |
| Strict | 8 of 13 | Code blocks, RC integrations, Visual Design Studio, debugger, Listen portal, video |
| Locked down | 0 of 13 | Everything: Pendo never loads |

**A quick demo:**
1. Open CSP Lab. The score card and matrix fill in within a few seconds.
2. Walk through Broad vs Strict using the "Talking points" cards.
3. Click **Open ↗** on a column to show the client the real CSP errors in DevTools.
4. Paste the client's CSP header under **Check a client's policy** and click **Test in column 4**. The page lists the sources to add and gives an updated policy to copy. Pasted text stays in the browser and is never sent anywhere.
5. Use the builder to copy a Pendo-ready policy for the features and region the client uses.

**How it works:**
- `csp-lab.html` is the test page each column loads in an iframe. GitHub Pages can't send HTTP headers, so the page applies the policy as a `<meta>` CSP tag, then loads Pendo and reports results back to the tab.
- Meta tags can't test `frame-ancestors`, `report-uri`, `report-to` or `sandbox`. Check those on the client's real site.
- "Live" rows use real Pendo traffic. "Probe" rows try the same kind of request Pendo makes and use the browser's CSP verdict.
- If an ad blocker stops Pendo, the row shows **?** ("not CSP") instead of Blocked.
- Presets use the Balboa Partner Sub hosts (subscription `5805819337834496`, US region). The app uses Standards delivery, so `data.pendo.io` isn't needed in `script-src`.
- Test pages run Pendo as anonymous visitors. Find them in Pendo by the page URL `csp-lab.html`.

## Files
- `index.html`: the whole app (HTML, CSS and JavaScript in one file). Track event handlers live in the "TRACK EVENT PRACTICE ZONE" block at the bottom.
- `csp-lab.html`: the CSP Lab test page. It isn't a nav page, so it has no side nav.
- `CLAUDE.md`: instructions for anyone editing the site with Claude.
- `README.md`: this file.

## Editing
- Pull before editing, since several people push to this repo.
- Every push to `main` republishes GitHub Pages in about a minute.
- Never add a Pendo integration or API key. The repo and site are public.
- Browser storage used by the demos: `eb-user` (sign-in), `eb-announce-dismissed` (Explore announcement), `eb-consent` and `eb-consent-settings` (Cookie Consent), `eb-csp-settings` (CSP Lab columns and builder choices).
