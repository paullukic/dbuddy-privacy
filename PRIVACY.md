# Privacy Policy — DBuddy

Last updated: 2026-12-17 (Sync duel stats with my DBuddy account: off unless you turn it on, then your duel history is kept with your account; Popular themes: a weekly order of themes, from the anonymous theme counts, is published and downloaded; New Year Binder: your binder, its coins, the cards you drew and your last pack results are kept with your account, and the cards you drew stay under your Discord id after Delete account; each pack is a line in a pack log the DBuddy team sees as a daily summary; before: 2026-12-10, Keep duel stats: your duel history stays in your browser and is never sent unless you turn on Sync; before: Link my email, a code mailed through Brevo; masked hints of Buy Me a Coffee emails and how long they stay)

DBuddy does not sell personal data, and shows no ads. Most of it works only in your browser. DBling coins and sharing your own rarities use a small server of ours, and only after you press **Connect Discord**. A few requests are made without it; every one is listed below.

## Without connecting Discord

What you make and choose stays on your device:

- Your settings (theme, colours, keyboard shortcuts, muted usernames, alert choices, window positions).
- Your duel history, only if you turn on Keep duel stats (Stats tab): for each duel you play, its result, your deck, the format, duel type, rated or not, the opponent's DuelingBook name, who went first in each game and how it ended, rock-paper-scissors (every throw), DuelingBook's id of the duel, when it started and ended, whether you hosted or joined the room, and any corrections you make to a record. It stays in this browser and is never sent, unless you connect Discord and turn on Sync duel stats with my DBuddy account (below); you can download it (CSV or JSON) or delete it there.
- Your notes, action log, background image, your own Think and Thumbs Up emote pictures and Rock, Paper, Scissors pictures (only you see them; they are never uploaded), custom CSS, and the finishes you give your cards.

All of this is kept in your browser's extension storage. Settings also sync between your own browsers if you use Chrome sync. You can export or import it in the Settings tab, under Backup and reset. "Reset all settings" there puts your settings back to default, removes your emote and Rock, Paper, Scissors pictures, and clears the cached overframe images and the list of cards they came from. The settings from before a reset or an import are kept in this browser for a day so you can undo it. The foil images DBuddy draws for itself stay on your device until the next update redraws them. They hold nothing about you. Removing the extension erases all of it.

**Other players' rarities**: while Show rarities is on (it starts on), DBuddy asks our server which rarities the other player shares when you play a duel, and which ones both players share when you watch a duel or open a replay. The request carries that player's DuelingBook name, and nothing about you or your cards. It is made whether or not you have connected Discord. Our server only looks the name up and stores nothing from the request; like any request it reaches our host (Cloudflare) with your IP address, and Cloudflare keeps standard request logs for a few days, which can include the address asked for (and so the name). Switch Show rarities off in the Rarities tab to stop it.

**Rarity list updates:** on install, and at most every 2 days after, DBuddy asks our server whether the list of real card rarities changed, and downloads it if so. These requests carry no account or settings, and our server keeps nothing from them. Like any request, they reach our host (Cloudflare) with your IP address, and on Firefox with the random id of your install, neither of which we store.

**Anonymous theme count** (on unless you switch it off): DBuddy shows a one-time note on duelingbook.com first, and sends nothing until that note has been shown. After that, once a day, if you have not connected Discord, DBuddy sends our server only which theme you have on (or "no theme"), and our server only adds 1 to that theme's count for the day (kept 30 days). Our server keeps no id, name, account or address; Cloudflare, which hosts it, keeps standard request logs (such as your IP address) for a few days. Switch "Share anonymous theme counts" off in Settings › Privacy to stop it. On Firefox it is also sent only if you allow technical data for DBuddy.

**Popular themes:** once a week our server turns those daily counts into an order of themes, most used first, and the theme gallery's Popular pill sorts by it. Only the order is published, never a count, and nothing in it is about one player. On install, on update and at most once a week after, DBuddy downloads that order; like the rarity list check, the request carries no account or settings.

**Events:** while the Home tab is open, about every 45 seconds, DBuddy asks our server whether an event (such as the New Year Binder) is on, and never after February 1, 2027. Like the rarity list check, the request carries no account or settings, and our server keeps nothing from it.

The extension reads public files from DuelingBook's own image server (images.duelingbook.com), the same ones the site loads.

**Overframe images**: if you or a player you watch shows a card as Overframe (UR) or Overframe (ST), DBuddy downloads that card's overframe images from our image server (dbuddy-assets.shadow-lukic31-6cc.workers.dev). Like any web request this shows the server your IP address and which card's images were asked for. No cookie or id is sent, and we keep no logs of these requests. The images are kept in your browser so they are not downloaded again.

**Theme images**: some themes download pictures from the same image server while they are on: Mirror Flower and Dominus Impulse (with Theme decorations), and Blackwing, Cyber Dragon, Frog, Sky Striker, Destiny HERO, Dracotail, Fusion, Sakura and Spell Card (with Painted backdrop). DBuddy also checks a small file there once in a while that can switch them off. Like the overframe images, this shows the server your IP address and which files were asked for; no cookie or id is sent, we keep no logs, and the images are kept in your browser.

## With "Connect Discord" (optional)

DBling coins, bought finishes and showing your finishes to opponents need an account. Your Discord account is that account. When you connect, our server (Cloudflare Workers and Cloudflare D1, stored in Europe) keeps:

- **Your Discord user id**, and a **hash of your Discord email** (SHA-256, plus a masked hint such as `p•••@gmail.com`). Discord only gives us the email if it is verified. It is used only to match your Buy Me a Coffee membership and tips to your coins. We never keep the email itself, your Discord name, your messages or your password.
- **Your coins**: balance, membership tier, whether it is paid yearly, and a history of grants, purchases, undone purchases, rarities sold back, tips and top-ups.
- **What you bought**: the finishes and looks per card name, and a copy of the finishes your cards show, so a new browser can get them back. Your purchases of the last hour (what each bought and cost) are kept for 60 minutes so you can undo one, along with how many undos you used this month and which finishes were free pre-2.0 gifts that cannot be sold back.
- **Your DuelingBook name**, linked when you log in, if Opponents see my rarities is on (it starts on). Opponents who use DBuddy then see the rarities you own. Turn it off in the Rarities tab, and your shared list is deleted.
- **Codes**: your tip code, the creator code you used or own (creator program), your friend code, who invited you with theirs, and the players who used yours (invite a friend), with whether each one has counted for the friend reward yet.
- **Bugs you reported** (Bug Hunter): each bug the DBuddy team confirmed for you (its severity, a link to your report, a one-line summary, the team member who confirmed it and when), your Bug Hunter level, and when you last bought something with coins (the Bug Hunter monthly coins need a purchase in the last 90 days).
- **Which DBuddy theme you have on**: only the theme's name (or "no theme"), sent with the coin refresh, and the days of the last 30 on which each theme was on. It shows us which themes people use, so unused ones can be retired. Nothing else about your settings is sent. On Firefox it is sent only if you allow technical data for DBuddy.
- **Your duel history, only if you turn on Sync duel stats with my DBuddy account** (Stats tab; off unless you turn it on, and only while Keep duel stats is on): the same records Keep duel stats keeps in your browser (above), **including your opponents' DuelingBook names**, so they come back on every browser where you connect the same Discord and turn Sync on. Kept per month, with your account, in the same Cloudflare D1 database, at most 4 MB per account. Kept until you turn Sync off on any of your browsers (the account's copy is deleted at once and Sync turns off on your other browsers; each browser keeps its own duels), press Delete duel history with Sync on (the duels played before you pressed it are deleted from the account and from every synced browser), or delete your account. Disconnecting Discord stops the sync in that browser and keeps the account's copy. Duels synced into a browser stay in it after Disconnect, like every duel it keeps: if someone then turns on Sync there with another Discord account, that browser's whole duel history goes to that account. On Firefox it is sent only if you allowed the data DBuddy asks for at Connect Discord.
- **New Year Binder** (Dec 26 to Jan 15, only if you open a pack on Home): the cards in your binder, the coins the event paid you, the rarities and card looks your packs drew (they are yours to keep, also after the event), how many packs of each format you opened today, and your last 20 pack results (so a retried request is never charged twice). Each pack is also a line in your coin history, and one line in the event's pack log (the day and time, your Discord id and DuelingBook name, the pack, whether you bought it and for how much, how many new cards and coins it gave, its best rarity): the DBuddy team reads a daily summary of it (packs, coins, top buyers by name and id, best pulls) in a staff-only Discord channel. The pack log is deleted a week after the event ends. Seeing whether the event is on asks our server with no account or settings.
- **Joining our Discord** (only if you tick "Also join the DBuddy Discord" at Connect Discord): Discord then also asks to let us add you to a server. That permission is used once, to add you to the DBuddy server, and is never stored. We keep whether you are in our server and whether its one-time 100 coins were paid.
- **Your Discord roles in our server** are read to give your monthly coins (Supporter, Duelist, Legend, Godlike, Coffee, Content Creator).

## Buy Me a Coffee

When someone tips or becomes a member on buymeacoffee.com/sudbina, Buy Me a Coffee sends our server the payment (amount, the message, the supporter's email). We use it only to add coins, or the membership tier and its Discord role, to the account whose tip code is in the message, or whose linked email matches. We keep the payment id and amount with your coin history, and the email as a hash plus a masked hint (such as `p•••@gmail.com`, never the email itself), so our team can see which payments are not linked to any account yet. A tip that matches nobody waits, as a hash, for up to a year; a membership waits while it runs. The masked hint goes 30 days after its email last had a running membership or a waiting tip. So that a membership pays its monthly coins to one account even if its email moves, we note which account was paid each month, as a one-way hash of the account, for this month and the last.

If a payment cannot be applied automatically, we keep its details (amount, level, status, the masked email and a hash of it, never the email itself, your name or your message) for 90 days so a moderator can sort it out, longer only if our moderators could not be told about it yet.

An email is linked to an account only when it is proven: your Discord-verified email when you connect, a code we email to it (Link my email, below), or a moderator who checked it with you (they see it only masked afterwards). A proven email belongs to the account that proved it last: if another account had it, it moves, our moderators see that it moved, and the account that had it is told in a private channel only it can see (or by our moderators, when that channel cannot be opened). An email proven by a code is noted as such (its hash and your account), so connecting a Discord account that uses the same email does not move it; the note goes when you unlink the email or delete your account.

**Link my email** (Rarities tab, optional): if you paid Buy Me a Coffee with another email than your Discord one, you type that email and we send a 6-character code to it. To send it, the email goes to **Brevo** (brevo.com, Sendinblue SAS, France), the service that delivers our emails; Brevo receives the address and the message with the code and keeps its usual sending records under its own privacy policy. We never store the email you type: we keep a hash of the code, tied to your account and a hash of the email, for 15 minutes (until it is used or expires), and a count of codes sent per hashed address for the current day (so nobody can flood an inbox), which is removed the next day. When you type the right code, the email is linked as above.

If you allow it, the "Or tip" link fills your tip code into the Buy Me a Coffee message box for you. That is the only thing DBuddy does on buymeacoffee.com, and only when you click it.

## Who can see what

- **Opponents** who use DBuddy see the finishes you own, under your DuelingBook name, while sharing is on.
- **The player whose friend code you used** sees your DuelingBook name (if you linked one) in their list of players who used their code, and whether you have counted for their reward yet. Never your Discord name, id or email.
- **Our Discord moderators** see coin events in a private staff channel: your Discord user, coins added or spent, tip and membership amounts, and masked emails (`p•••@gmail.com`). They use it to help with missing coins and to stop abuse.

## Tournament coins (partner Discord servers)

Some partner servers run DuelingBook tournaments with RetroBot, a tournament bot. With the partner's permission, our bot reads the results RetroBot posts in their tournament channels. It only reads; it never posts there. When you place in the paid top places, the coins go to the DBuddy account of your Discord id. We keep:

- **The tournament results we read**: for every match line RetroBot posts, the Discord ids of the players, the names RetroBot shows, the DuelingBook names shown as "(DB: …)" when there are any, who beat whom, and the message ids and times. This covers every player in a watched tournament, also players who do not use DBuddy, because the bracket is rebuilt from all its matches. Only these fields are kept, not the message text.
- **What was paid**: placement, coins, how the player was matched (Discord id, DuelingBook name, or a moderator), and a moderator's review if there was one.

Our moderators see these in the staff channel, as with other coin events. A player who has a DBuddy account and is on our Discord is told about the coins in a private channel only they can see.

## Deleting your data

- **Disconnect** signs this browser out.
- **Turn off Sync duel stats** (Stats tab, on any of your browsers) deletes the synced duel history from our server at once and turns Sync off on your other browsers; each browser keeps its own copy.
- **Delete account** (Settings tab, under Account) deletes your account from our server: coins, purchases, codes, synced duel history, linked email, a pending Link my email code and the note that you proved an email, names and coin history. The day's count of codes sent to an address stays until the next day, without your account. The finishes on your cards stay in your browser until you clear them.
- What stays: a one-way hash of each Buy Me a Coffee payment made to the account, with no name, email, amount or link to you, so the same payment can never pay twice; that your Discord id once used a creator code (so a code cannot be used twice), that it once used a friend code and when (so it cannot use another; who invited you is removed, and you leave their list), how many players counted for your own friend code in all and this month and which friend milestones were paid (no names: so the friend limits and milestones do not start again), whether it already got this month's coins, the New Year Binder cards it found and coins it was paid (so deleting and reconnecting does not pay them again) and the rarities and card looks its packs drew (they are yours: reconnecting gives them back), the New Year Binder pack log lines (until the log is deleted, a week after the event), how many packs of each format it opened that day (so deleting does not reopen the day's packs), the one-time tip bonus, the one-time Discord join bonus and the pre-2.0 finish claim (so deleting and reconnecting does not hand them out again; no coins, purchases or links), the bugs the DBuddy team confirmed for your Discord id and which of them were already paid, your Bug Hunter level and the month its last monthly coins were paid (so the level and role come back if you reconnect, and no bug or month is paid twice; coins still held for a new Discord account go with the account), Buy Me a Coffee payments and memberships kept by email hash, Discord roles you were given (paid tier and Annual roles go when a plan is linked, and reconnecting with the same email gives them back while the plan runs), and past posts in the staff channel, including a creator's id and amounts if they delete with money on record. Email us to remove those too.
- **Tournament records also stay**, with your Discord id, for audit: the results we read (above) and the placements paid. They show which placement was paid to whom, so a placement can never be paid twice, and a moderator can check a payout later. After you delete your account, no tournament message is sent to you: notices skip deleted accounts.
- Or email us and we delete it for you.

## Permissions

- **storage**: to remember your settings and notes.
- **unlimitedStorage**: so a large background image, your own pictures and the foil images DBuddy draws fit on your device. Nothing is uploaded.
- **scripting**: to re-attach the extension to DuelingBook tabs that were already open when it was installed or updated, to load a theme's attack effect or animated scene from the extension's own files when a DuelingBook tab needs it, and to fill your tip code on the Buy Me a Coffee page when you click "Or tip".
- **identity** (optional, asked when you press Connect Discord): to log in with Discord.
- **Our points server** (optional host permission, asked with Connect Discord): to read and update your coins, and your duel history while Sync duel stats is on.
- **buymeacoffee.com** (optional host permission, asked the first time you click "Or tip"): to fill in your tip code.
- The extension itself runs only on duelingbook.com.

## Contact

Questions or deletion requests: paul.lukic94@gmail.com, or ask a mod in our Discord: https://discord.gg/XtP5Vj4q3C.

Publisher: Sudbina
