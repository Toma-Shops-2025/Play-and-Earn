# Fix Google Play metadata policy rejection

## Common rejection: promotional text in the **app name**

If Policy status shows **Metadata policy** and **Where this issue was found → App name (en-US)** with evidence like `CashOut Every 3Hrs` or `PlayNEarn - CashOut Every 3Hrs`:

- **Why:** Google does not allow **price or promotional details** in the title (payout frequency, “free money,” “cash out now,” discounts, etc.). A subtitle after a dash counts as part of the app name.
- **Fix:** Set **App name** to exactly the brand name—no tagline:

  `Play N' Earn`

  Remove anything after a hyphen, pipe, or colon (`- CashOut Every 3Hrs`, `- Earn Real Money`, etc.). Keep “every 3 hours” and cashout rules in the **full description** or **in-app FAQ**, not the title or short description.

Then **Save** the main store listing and **resubmit** the rejected release (or submit a new release if Console requires it). You usually do **not** need a new APK for a title-only fix.

---

Google may also flag **Full description (en-US)** for misleading or noncompliant listing text (for example: “Join millions of players…”, hype about wallets, or multiple exclamation marks). That copy is **not** in this repo—the compliant version lives in [store-listing-en-US.md](./store-listing-en-US.md).

## What to change in Play Console

1. Open [Google Play Console](https://play.google.com/console) → your app (**Play N' Earn**).
2. Go to **Grow** → **Store presence** → **Main store listing** (or **Store listing**).
3. Replace **every** customer-facing metadata field below—Google can reject if **any** field still has old marketing language.
4. Save, then create a new release (or resubmit the rejected one) so the listing update is reviewed with the build.

### Do **not** include in title, short description, full description, or promo text

- Unverifiable popularity: “millions of users,” “everyone is playing,” “join the crowd”
- Rankings or awards: “#1,” “best,” “top,” “app of the year,” “highest rated”
- Guarantee or hype: “it works!!!,” “guaranteed cash,” “free money,” “get rich”
- Misleading store performance claims

Screenshots and the **feature graphic** must match real in-app behavior—no extra cash amounts or “win $500” text that the app does not show.

---

## Copy-paste: compliant listing (en-US)

### App name

`Play N' Earn`

(Keep it short and factual—no taglines in the title.)

### Short description (≤ 80 characters)

```
Virtual coin arcade: spin, slots, scratch cards, and daily rewards.
```

### Full description

```
Play N' Earn is a casual rewards app with virtual coins and balance tracking. Enjoy Lucky Spin, Lucky Slot, Scratch Card, and Flip Card mini-games, collect daily check-in rewards, and track your progress on a colorful mobile dashboard.

Important: Reward balances are virtual for entertainment unless the publisher enables verified payouts. The app contains ads (rewarded video). This is not real-money gambling. There is no in-app purchase store in the current build.

Features:

• Virtual coin wallet with timed conversion to simulated cash
• Four mini-games with rewarded play actions
• Seven-day daily reward streak
• Profile customization (avatar and theme)
• Privacy-friendly: progress saved on your device

Questions? Contact support at the email shown on the Play Store listing.
```

### Promo text (optional, ≤ 140 characters)

```
Mini-game arcade with virtual coins and daily rewards—entertainment only, no real-money payouts.
```

---

## After you update the listing

1. **Policy status** → open the metadata issue → confirm it shows the violation on fields you already fixed (sometimes review lags until resubmit).
2. Upload a build if Play Console still shows **Update rejected** on a release—you may need a new release with the same or bumped `versionCode` ([ANDROID_RELEASE.md](../ANDROID_RELEASE.md)).
3. If rejection persists, check **all languages** under store listing and **Custom store listing** experiments for leftover old text.

## In-repo reference

- Canonical strings: [store-listing-en-US.md](./store-listing-en-US.md)
- Full checklist: [PLAY_CONSOLE_CHECKLIST.md](./PLAY_CONSOLE_CHECKLIST.md)