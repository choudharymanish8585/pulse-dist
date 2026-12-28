# Pulse releases

Each `v<version>/` folder holds one release: the iPhone/iPad app and the Mac app, built from one
commit, with a `RELEASE.md` saying which.

Apple does not let an app like Pulse go in the App Store, so it is installed by *sideloading* —
putting the app on the phone yourself, signed with your own Apple ID. The app then has to be
re-signed every seven days, which is what SideStore automates. That is the reason for all the
machinery below.

---

# Part 1 — Making a release (you)

```
./scripts/new-version-release.sh 1.2.0              build and stage
./scripts/new-version-release.sh 1.2.0 --publish    also make it installable by other people
```

The script refuses to run with uncommitted changes, so a version number always points at a commit.
It builds the web bundle, the iOS app and the Mac app, writes `releases/v1.2.0/`, regenerates the
source feed and commits. It does not push: run `git push origin main` yourself.

`--publish` additionally copies the build into `public/` and deploys the hosting Worker. **At that
point anyone who has the address can download it** — the phones installing it have no credentials to
present, so the download cannot be gated. The address has a random part so it is not guessable, but
that is obscurity, not a lock. Leave `--publish` off for a build you only want on your own devices.

One build covers iPhone and iPad: the app is universal and SideStore installs the same file on both.
The Mac app is a separate binary from the same source.

### What SideStore shows

- **What's new** under each version comes from `releases/v<version>/NOTES.md`. Write `releases/NEXT.md`
  before releasing to word it yourself; otherwise the script lists the headline of every commit since
  the last release.
- The tagline ("What the world is watching"), description and colour are in
  `scripts/make-source-json.py`. Pulse's page has no screenshots, by choice.

### Versioning

Plain `major.minor.patch`. The number goes into the app, so a phone can tell one build from the next
and SideStore can offer an update. Bump the patch for fixes, the minor for anything people will
notice, the major when you decide it is warranted.

### Where things go

| Path | What |
|---|---|
| `releases/v1.2.0/Pulse.ipa` | iPhone and iPad, unsigned |
| `releases/v1.2.0/Pulse-macOS.zip` | the Mac app |
| `releases/v1.2.0/RELEASE.md` | what it is and which commit it came from |
| `public/source.json` | the feed SideStore reads (regenerated every release) |
| `public/releases/v1.2.0/` | only after `--publish`: the copies that get served |

---

# Part 2 — Installing Pulse (friends and family)

Send someone this section and the source address. They need a Mac or PC **once**; after that their
phone does the work.

## What they need

- An iPhone or iPad on iOS 17 or later, **with a passcode set**
- An Apple ID (a free one is fine)
- A Mac or Windows PC, for the first-time setup only
- Wi-Fi — this does not work over mobile data
- About twenty minutes, most of it waiting for two restarts

## Step 1 — Install SideStore on the phone

SideStore is the app that installs Pulse and keeps it alive.

1. On the computer, install **iloader** from <https://iloader.app>.
2. Connect the phone by cable. Tap **Trust** on the phone and enter the passcode.
3. In iloader, sign in with the Apple ID, select the phone, then **Manage Pairing File → Generate**
   (phone unlocked, on the Home screen). Tap **Trust** again.
4. Press **SideStore (Stable)** and wait.

> **If sign-in fails with `-20970`, `-22410` or `-29004`:** Apple keeps changing what it accepts, and
> the public SideStore build lags behind. Ask Manish for the patched `SideStore-patched.ipa` and use
> **Import IPA** instead of the SideStore button. See "Known problems" at the end.

## Step 2 — Trust it, and turn on Developer Mode

1. **Settings → General → VPN & Device Management** → tap the entry named after the Apple ID →
   **Trust** (on iOS 18+ this says **Allow & Restart**) → passcode. **The phone restarts.**
2. **Settings → Privacy & Security** → scroll to the bottom → **Developer Mode** → on.
   **The phone restarts again**, then asks to confirm. Say yes.

Both restarts are required. Skipping Developer Mode is why SideStore opens and then installs nothing.

## Step 3 — The VPN that is not really a VPN

SideStore talks to the phone *through* the phone, which iOS only allows over a local tunnel.

1. Install **WireGuard** from the App Store.
2. Download the config: <https://github.com/SideStore/SideStore/releases/download/0.3.1/SideStore.conf>
3. WireGuard → **+** → **Create from file or archive** → pick `SideStore.conf`.
4. **Allow VPN Configurations** → passcode. Turn the **SideStore** tunnel on.
5. In SideStore: **Settings → User Customizations → EMProxy (WireGuard) Server** → on →
   **Restart Now**. *Easy to miss, and nothing works without it.*

It routes only `127.0.0.1`: nothing leaves the phone, despite the VPN badge in the status bar.
**It has to be on for every install and every refresh.**

## Step 4 — Sign in to SideStore

Tunnel on, on Wi-Fi, open SideStore and sign in with the Apple ID. Enter the two-factor code
promptly — dawdling there causes its own error.

Then **My Apps → tap the "7 DAYS" counter next to SideStore** to let it refresh itself once. Do this
before installing Pulse: it proves the whole chain works.

## Step 5 — Add Pulse

1. SideStore → **Browse → Sources → +**
2. Paste the source address Manish gave you (it ends in `/source.json`)
3. Open **Pulse** in that source and tap **Free** / **Install**

Adding the source rather than a file means new versions show up as **updates**.

Sign in to Pulse itself with the details Manish gives you.

## Step 6 — Keeping it working

Apple's free signing lasts **seven days**. To extend it: turn the WireGuard tunnel on, open SideStore,
**My Apps → Refresh All**. Ten seconds, and worth doing every few days rather than on day seven.

To make it mostly automatic: **Enable Background Keepalive** in SideStore's settings, iOS
**Settings → General → Background App Refresh** on, and leave the tunnel connected. Treat it as a
bonus — free-signed apps cannot use the normal background machinery, so keep the manual habit.

**A free Apple ID allows three sideloaded apps at once.** SideStore and Pulse are two of them.

## The Mac app

No SideStore needed. Unzip `Pulse-macOS.zip` into **Applications**. First launch: right-click the app
→ **Open** → **Open** again, since it is not notarised by Apple.

---

# Known problems

**Sign-in fails with `-20970`, `-22410`, `-29004`, or "account information was entered incorrectly".**
Apple changed its sign-in checks in October and November 2026 and the public SideStore build has not
caught up (SideStore issues #1745 and #1772, both open). The password is usually not the problem — on
`-20970` it is not even sent. Use the patched build, and in **Settings → User Customizations →
Anisette Client Configuration** set:

```
Client Info:   <MacBookPro17,1> <Mac OS X;27.2.1;26B131> <com.apple.AuthKit/1 (com.apple.akd/1.0)>
User Agent:    akd/1.0 CFNetwork/3896.200.61 Darwin/27.2.0
Serial Number: C02000000000
```

then **Save Overrides → Reset adi.pb → force-quit → sign in**. These values have to agree with each
other; mixing them with others causes an "environment mismatch".

**"Unable to install" or nothing happens.** The tunnel is off, or the phone is on mobile data.

**The day counter stops going down after a refresh.** The refresh failed silently. Check the tunnel.

**Pairing file invalid.** Pairing files expire after an iOS update, a reset, and sometimes for no
reason. Regenerate it in iloader and import it again in SideStore.

**Never tap Update on SideStore itself** if you are on the patched build — an update replaces it with
the public one, which cannot sign in.
