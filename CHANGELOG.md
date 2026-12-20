# Changelog

What's new on [grope.dev](https://grope.dev), newest first.

Found a problem or have an idea? [Open an issue](https://github.com/MintyRX/Illegal-Photos-Public/issues/new/choose).

## 2026-12-20

### Improved

- **Steadier release checks:** the editor save check no longer trips on the templates panel's button on phones.
- **Updates go live more reliably:** work-in-progress branches no longer use up the site's daily build allowance.
- **Faster storage and domain numbers:** the Overview's storage total and the user counts on domain lists are now worked out by the database, so they stay quick and correct with any number of files or people.
- **Checked before every release:** the browser checks for sign-up, the editor, uploads and settings now run on every proposed change, so broken flows get caught before they go live.
- **Fewer broken releases:** a new set of browser checks signs up a fresh account and walks it through the editor, links, templates, uploads and admin on desktop and phone.
- **Steadier connections:** GitHub, YouTube, Twitch, Steam and Roblox cards on pages are better protected from one visitor overloading them, so they keep loading for everyone.
- **Idea form stays open:** the feature idea form on the home page can no longer be filled up by one person sending many ideas.
- **Emoji in names and descriptions:** a display name or template description that ends in an emoji at the length limit now saves instead of failing.


### New

- **Paste tools:** pastes now have a Copy button and a Wrap lines switch, so long lines are easy to read on a phone.
- **Search modules in Advanced:** type to find a module in the editor's list, then press Enter to open it.
- **Drag to reorder links:** grab a link by its handle and drop it where you want it.
- **Tidier module settings:** cursor trail options only show when a trail or click burst is on, volume and cursor size are sliders, and Discord status tells you to link Discord first.
- **Paste a link:** paste a web address into your Links and it's added with the right icon.
- **Reset look:** put a module's colours, sizes and choices back to how they started, without losing your text, links or images.
- **Save with Ctrl+S:** press Ctrl+S (Cmd+S on a Mac) in the editor to save your page.
- **Unsaved changes:** the editor asks before you leave with changes you haven't saved, and can save them on the way out.
- **Show on:** pick whether a module shows everywhere, only on phones and tablets, or only on computers.
- **Keyboard shortcuts sheet:** press ? in the editor to see every shortcut, with the right keys for Mac or Windows.
- **Redo in the editor:** step forward again after an Undo, with the Redo button or Ctrl+Shift+Z.
- **Find modules faster:** the Add module menu has a search box and groups, so "email" finds Contact and "tip" finds Support me.
- **Now:** a new module for what you're reading, playing, building or learning, with links and when you last updated it.
- **Support me:** a new module for your Ko-fi, Patreon, PayPal and other tip links, with an optional goal and progress bar.
- **Hours:** a new module for your opening or available hours, with Open now or when you open next, worked out in your time zone, and a switch that shows them in the visitor's own time.
- **Commissions:** a new module for your price list, with Open, Waitlist or Closed at the top and a button to request one.
- **Your email stays hidden on your page:** the Contact module now sends your address scrambled, so it isn't anywhere in your page until a visitor taps Show email.
- **Contact:** a new module with your email (hidden from bots until a visitor taps Show email, then one tap to copy), your phone number and a booking link.
- **Video:** a new module for a YouTube, Vimeo or video file on your card. It plays when a visitor taps it, so your page loads as fast as before.
- **Put your modules in your own order:** move any module on your card up or down in the editor, or reset to the built-in order.
- **Show a module only for a while:** any module on your card can now appear and disappear on its own. Set From and Until times in its settings, for example for an event.
- **Gallery alt text and captions:** describe each picture for people using screen readers, and add a caption that shows under it in the full-size view.
- **Local time:** a new module that shows what time it is for you, as a slim pill or a big clock under a day arc with a dot in your accent color where your day is. Search for your time zone or press Use mine; 12-hour clock and seconds are optional.
- **Countdown:** a new module that counts down to a date you pick, like a release, a birthday or a stream, as large numbers or a single line. When it hits zero it shows your own line and link, or hides itself.
- **Gallery:** a new module that shows up to 12 of your pictures in a square grid, 2 to 4 across. Click one to see it full size with its caption, and go through them with the arrows.
- **Status line:** a new module for a short line like "currently: building my page" that types out, fades or flips through up to 8 lines.
- **Quote:** a new module for a favorite quote and who said it, or up to 8 that take turns, as a pull quote, a quiet card or a slim ticker.
- **Tags:** a new module for up to 16 interest or skill tags with optional emoji, as hashtags, chips or a slowly scrolling marquee with a pause button.
- **Copy chips:** a new module for up to 6 things visitors copy with one tap, like your email, a wallet address or a gamer tag. Long values are shortened in the middle so both ends stay readable, and a Compact style fits them in one row of chips.
- **Timeline:** a new module for up to 8 milestones down a line in your accent color, as plain lines or small cards, each with when it happened, a title and an optional short note.
- **Q&A:** a new module for up to 10 questions visitors open to read your answers, as lines, cards or chat bubbles.
- **Four new card materials and three presets:** Obsidian (polished dark stone), Neon (a glowing line in your accent color), Mesh (soft pools of light) and Outline (only a line, so your background shows through). Use them for the whole card or any box, or start from the new Obsidian, Neon and Dusk presets in Page look.
- **Starter kits:** eleven one-click looks above the presets in Customize → Theme (Afterhours, Signal, Whiteout, Broadsheet, Arcade, Nightbloom, Gallery, Ledger, Late shift, Concrete and Broadcast). Each sets the colors, font, card, profile effect, entrance, name effect and cursor together. Hover one to try it on the preview, and Undo puts your old look back.
- **Page entrances:** your modules can now come in one after another when your page opens, with a fade, rise, scale or blur. Pick one under Page look → Entrance; hover a tile to see it. Visitors who turn off motion see your page at once.
- **Profile effects:** pick an effect that plays across your whole card, like embers, snowfall, rain on glass, petals, a starfield, a CRT sweep, an aurora or lightning. Find them under Page look in the editor: hover one to try it on your page, click to use it. They sit under your text so it stays easy to read.
- **Share your page, better:** the QR code now points to your custom domain when you use one, scans better as dark on white with a proper border, and downloads as a sharp PNG as well as an SVG.
- **Premade cursors:** the Cursor effect now has 30 ready-made cursors to pick from: arrows like Chrome, Gold, Ember, Neon and Pixel, and shapes like a crosshair, flame, ghost, skull, sword and cherry. Hover one to try it, click to use it. No upload needed.
- **Your new page isn't empty:** a page you just claimed starts with your name showing and your picture switched on, ready for you to add one, so your first preview has something to build on.
- **Separate domain for image links:** Image host now has its own Link domain list, so your screenshot and paste links can use a different domain from your page. Anyone already on a custom domain keeps it for both.
- **Link button styles:** Social links can now show as tiles, pills with each name, or full-width buttons, with soft, round or square corners and a hover effect: grow, lift, glow, fill or shine, and an optional ripple or sparkle burst on click. On phones, every icon is a full-size tap target.
- **See your upload key any time:** Dashboard → Image host → Desktop app now has Reveal and Copy for your key whenever you need it, not just when you make it. Keys made before today need one new key first.
- **Safer sign-in messages:** the login, sign-up and password pages now only show our own messages, so a link can't put made-up text on them.
- **Animated backgrounds:** the Background module has six new moving backgrounds in your accent color: gradient drift, contour lines, grain and light, dot ripple, starfield and liquid chrome.
- **Bigger uploads from the desktop app:** screenshots and screen recordings from the app can now be up to your normal file limit instead of 4 MB, so longer recordings upload too.
- **Big galleries load in full:** accounts with more than 1000 uploads now see every file in Image host and the page editor, the storage bar counts all of them, deleting an account removes all of its files, and the sitemap lists more than 1000 pages.
- **Music visualizer:** the Music player can show moving bars or a wave behind its seek bar, in your accent color. Turn it on with Visualizer in the player's settings. On phones, the seek and volume sliders are easier to grab.
- **Desktop app for Windows:** capture a region, your whole screen or a screen recording with one hotkey, and it uploads to your Image host with the link already copied. Get your upload key from Dashboard → Image host → Desktop app.
- **Easier with a keyboard and screen reader:** the home page and help center now name their menus and sidebars, so screen reader users can tell them apart and jump straight to the one they want.
- **More name effects and avatar decorations:** five new display name effects (champagne, frost, scanlines, focus pull and split color) and five new avatar decorations (eclipse, vinyl, comet, radar and crystals).
- **Preview templates with your own content:** the full template preview has a new switch, With my content, that shows the look with your avatar, name, bio and links, exactly as it would look after you use it.
- **More automatic checks:** uploads, pastes, custom domains, templates and view counts now have more automatic checks on the database rules behind them, so a change that breaks one is caught before it ships.
- **Click to enter styles:** the enter screen has five new looks: Terminal boot, Ticket stub, Iris, VHS and Press Enter. Pick one under Style in Click to enter.
- **Template previews:** template cards now show the real saved page, live, instead of a colour sketch. Click one to open a full preview with its intro, music and effects, switch between desktop and phone, and use it right from there.
- **Easier with a keyboard and screen reader:** after "click to enter" on a page, the next Tab goes straight to the page's first link, and pages without a name module and shared images now announce a title to screen readers.
- **Image host:** upload screenshots and clips from the new Image host page, sort them into folders, and share each one with a short grope.dev/i link that shows the picture or clip right in Discord. Set up ShareX in two clicks to upload every screenshot automatically, and share text with pastes at grope.dev/p.
- **More help articles:** the help center now has step-by-step guides for the desktop app and upload keys, ShareX, pastes, custom domains, custom cursors, display name effects, avatar decorations and template previews.
- **Divider:** a new module for a section break below the module you pick: a fading hairline, a row of spaced dots, a thin wave or a short label between two lines.
- **Custom domains:** pick a domain for your page and image host links in Premium → Domains, or add one you own. Your grope.dev links keep working.
- **Bio looks:** static bios can be a quieter note, hide ||redacted|| words under bars that lift on hover or tap, or sweep a marker behind ==highlighted== words.
- **Terms and privacy:** grope.dev now has a [Terms of Service](https://grope.dev/terms) and a [Privacy Policy](https://grope.dev/privacy), linked from the home page, sign-up and the help center. They spell out what we collect, why, and how to get it removed.
- **Safer admin tools:** staff can no longer ban or delete another admin without removing their admin role first, a file limit can't be set above the storage limit, and the admin panel now says so when a ban, invite or idea change didn't go through instead of reporting success.
- **Admin history:** the admin panel now keeps a list of what staff changed, who changed it and when, and shows the latest 50 actions.
- **Terms and privacy filled in:** the Terms of Service and Privacy Policy now name who runs grope.dev and the email to write to about your data.

- **Deleting your account cleans up your domains:** custom domains you added that are private or never went live are now removed with your account, and the Privacy Policy lists everything deletion removes.
### Polish

- **Links from just a username:** type only your username for GitHub, X, Instagram, TikTok, YouTube, Twitch and many more, and the link goes to your profile instead of nowhere. Each box now says what to type.
- **No empty links:** a link you added but never filled in isn't saved to your page anymore.
- **Screen readers:** the admin pages no longer have two main areas, so screen readers find their content properly.

### Changed

- **Editor settings are tidier and shorter on phones:** on/off settings sit on one line with their switch, so long lists like Discord badges take far less scrolling. Colour pickers, Add buttons and remove buttons match the rest of the editor, and names like Spotify, YouTube and HypeSquad are spelled right.
- **Cleaner dashboard and sign-in pages:** Image host, domain lists and templates look tidier, with bigger buttons on phones, clear hover states, a marked "In use" domain and empty lists that tell you what to do next. Log in and sign up show the Discord and Google logos and labelled fields, the Terms and Privacy pages have a contents list, and Help's popular guides read as a simple list. Badges, Links, Aliases and the decoration picker match the rest of the dashboard, and the 404, Verify and shared file and paste pages have bigger links to tap. On phones, charts show fewer dates, badge descriptions no longer cut off, and template tabs swipe sideways. Setting names read in plain sentence case, like "Icon colours". The help center header buttons and search, the template tags and favourite star, and the image folder picker are full finger size on a phone too. On a phone every tab switcher, on/off switch, the Save button, the logo, saved-look and upload actions and colour pickers in the dashboard are full finger size as well. The Help link in the editor bar is a proper button too. Errors say what failed, and empty lists say what to do next. The page address in the editor bar reads the same to screen readers as on screen.
- **Bolder Overview:** the dashboard opens with your page address as a big plate, an Open your page button and your view count front and centre, with your UID and storage underneath. Links in it are easier to tap on a phone, and the progress bar is white so the red dot stays the one accent.
- **Bolder Analytics:** your views for the chosen range are one big number with the chart right under it, and clicks, click rate and views a day sit beside it. Devices, links and referrers share one row. On a phone the range buttons are full finger size.
- **Links editor redesign:** your links now sit in a numbered list with each brand icon on its own colour, and Add a link shows every brand as a tile that lights up in its colour. Custom URLs have their own button. On a phone the icon picker buttons are full finger size.
- **Image host as a media wall:** your uploads fill a wall in their own shapes instead of small boxes, with copy, folder and delete over each picture when you point at it. On a phone the folder picker on each file is full finger size.
- **Sharper sidebar:** the page you are on now has a chrome bar on the sidebar edge, help and community links sit together under a line, Share moves next to Log out, and the sidebar is tighter so more of it fits without scrolling. On a phone the menu, search and close buttons are full finger size.
- **Settings, regrouped:** Settings now splits into Profile, Sign-in and security, and Danger zone, with each setting explained on the left and its controls on the right. Your username shows as your full grope.dev address, and linked accounts show the Discord and Google logos.
- **Badges, as a collection:** the Badges page shows your badges on a stage beside the list, exactly as your page shows them, and the badges you can still earn sit in a grid with how far along your collection is. On a phone the reorder arrows and colour picker are full finger size. With every badge hidden, the stage says how to show one again.
- **Claim your page, stamped:** when you pick your username, it now shows on a grope.dev plate, exactly as your address will read. Display name is marked optional.
- **Aliases on plates:** each alias now shows on its own grope.dev plate with the page it leads to, and you type a new one straight onto the next free plate.
- **Metadata preview, for real:** Premium → Metadata now previews your link as a Discord message with its embed and as a browser window with your tab and address, and the preview stays in view while you edit.
- **Tidier editor list:** in Customize → Advanced, modules and connections now sit in one ruled list each with a count of how many are on, one-line descriptions that open in full when you expand a module, and clearer setting labels. On a tablet the preview now sits beside the settings instead of under them.
- **Easier help center:** help topics show their number and article count, each topic lists its articles as numbered rows with links to the other topics underneath, and articles read at a comfortable width, each section starts under a thin line, phones get an On this page list at the top, and Previous and Next show which section they lead to.
- **Shared files and pastes look like grope.dev:** grope.dev/i and grope.dev/p links now open with the grope.dev bar and the owner's page as a plate, the picture on a lit stage, pastes in a file window with a line count, and the size and date underneath. Long paste titles wrap instead of being cut off.
- **Templates store, featured:** the template people used most this week now leads the library in a wide card, cards lift a little on hover, tags show as chips, and the favourite star is easier to tap. The favourite star is full finger size on a phone.
- **404 pages and admin:** missing pages show a large chrome 404 with clear ways back, and the help one lists every help section. The admin page has its figures in one strip, a bar that jumps to each section, a status on every invite and named columns over the user list. The 404 message wraps evenly, so no word is left alone on its last line.
- **Two-factor code and Discord verify:** the two-factor code shows as six boxes that fill as you type or paste. The verify page lists its two steps, shows a check when you're verified, and highlights the date you can verify from. The note about Authorized Apps is a plain line that names each step in words.
- **Theme and layout panels:** theme presets show a small card in their own colours and tick the one you have on. Card and Free canvas are two pictures to pick from. Box sizes read as percentages, and custom CSS counts its characters as you type. The reset link is full finger size on a phone.
- **Calmer home page:** fewer floating stickers beside the headings, no repeated "Suggest a feature" line under the modules, and more room above Two live pages. The last row of the free vs premium table no longer stays faded, so it is easier to read.
- **Every module has its own picture:** on the home page module list, Banner, Discord server, Metadata, Falling particles, Animated tab title and Click sound now show a small picture of what they do instead of a plain plus.
- **Cleaner demo page:** the demo page at grope.dev/demo now has a neutral grey avatar and background, and its name has no glow, so it matches the site.
- **The desktop uploader looks like the rest of grope.dev:** bigger buttons and switches that are easier to hit, labels screen readers can read, at least 13px text, steady tiles that no longer tilt, and red kept for the one thing that needs you on each screen.
- **Honest save status:** the editor stops saying "Saved. Your page is live." as soon as you change something again.
- **See a module before you add it:** in the Add module menu, the new modules show a short description and a small preview with sample content when you point at or tab to them. On a phone, the first tap shows the preview and the second adds the module.
- **Badge names stay on screen:** on small phones, the name that pops up over your first or last badge no longer runs off the edge of the screen.
- **Custom domains work like a community list:** add your own domain as public (anyone can use it) or private (just you), and apply any public domain from the searchable list. Your page and your image host links and pastes all use the domain you apply.
- **Your domain everywhere in the dashboard:** once you pick a custom domain for your page, the sidebar, Overview, Share your page (link and QR code), the editor, Aliases and Metadata all show and copy your page on that domain.
- **Still cursors with reduced motion:** if your device asks for less motion, a custom cursor picture now still shows. Animated cursors show their first frame instead of moving.
- **New Discord invite:** join our Discord at discord.gg/gropes.
- **Safer desktop app:** the desktop app now opens only secure (https) links, refuses permissions it doesn't need, checks file sizes before loading a file, and encrypts an upload key that was saved unencrypted before. Version 0.3.1.
- **Desktop uploads that stall stop and offer Retry:** if nothing moves for 30 seconds the app says the upload stalled and shows a Retry button, and big files show how far along they are. Version 0.3.2.
- **No dead links from the desktop app:** a screenshot or recording only gets a working link once the site has checked it really uploaded. Uploads that never finished are cleared on their own and give your storage back. Update the app to 0.3.0 to have links checked right away.

- **Animated cursor files:** a broken or oversized .ani cursor no longer freezes the page or the upload. Very long cursors keep their first 300 frames.
- **Particle parallax off:** switching Mouse parallax off now settles the particles back to the centre instead of leaving them shifted.
- **Dashboard fits small phones:** Overview, Image host and Badges no longer run off the side of a narrow phone, and buttons, tabs, switches and the menu are easier to tap.

- **illegal.photos is now grope.dev:** new name, new address, same site. Your page, username, badges and settings stay exactly as they are, and your page lives at grope.dev/yourname.
- **Discord messages in red:** messages from our Discord bot now use the site's red and a new red banner.
- **New account emails:** the sign-up, password reset and email change emails now carry the grope.dev look, a plain link to copy if the button doesn't work, links that work on any device, and a confirm button so email safety scanners can't use up your link before you click it.
- **New logo:** a chrome G for grope.dev, on the tab icon, the home screen icon, Discord messages, the loading screen and the keys on the home page.
- **Premium checks ready:** once premium launches, aliases and a custom domain for image links only work on a premium plan, and anyone who leaves premium can still remove their domain or switch back to the main one.
- **New Discord banner:** a new 3D grope.dev banner on our Discord bot's messages, old ones included: the chrome G swinging on a chrome chain.
- **Freed domains come off our host too:** when a domain someone started setting up but never finished is freed for someone else, it's now removed from our hosting as well, so the new owner starts clean.
- **New Discord invite:** every Discord link on grope.dev now uses our new address, discord.gg/gropes.
- **Tidier color pickers:** color settings in the editor are now one short row each, a rounded swatch with its hex code, every Connections module shows its icon so the names line up, and picture-only modules (Avatar, Banner, Card) no longer show a Text Color setting they don't use.

### Fixed

- **Emoji stay whole:** a name, template description, paste preview or message cut at its length limit no longer breaks an emoji in half, and the round initial in the dashboard menu shows your emoji when your name starts with one.
- **Private domains show only you:** a private custom domain now shows only your own page, files and pastes, not other people's.
- **Removing a domain:** removing a domain works again when people use it for both their page and their image links, and it only says Removed once it really is gone.
- **Back to grope.dev any time:** you can switch your links back to grope.dev even after premium ends.
- **Emoji in folder and paste names:** a folder or paste title that ends in an emoji right at the length limit now saves instead of failing.
- **New folder in the gallery:** New folder… now asks for a name instead of making a folder with a broken name.
- **ShareX setup keeps your desktop app working:** Download ShareX config now uses your current upload key, so the desktop app keeps uploading. A new key is only made if you have none, or yours is too old to show again.
- Logging in before you've claimed your page goes straight to Claim your page, and claiming it no longer flashes that screen a second time.
- **Clips play in Discord:** image host links to a video now show as a playable clip in Discord instead of a plain link.
- **Help center and Badges with a keyboard or screen reader:** each help topic in the sidebar now has its own open and close button next to its link, and the badge preview is announced as a preview.
- **Image host with a screen reader:** each picture and clip in your gallery now reads out what it is, when it was uploaded and its size, instead of an unnamed link.
- **Domain lists on phones:** the Apply button now always sits on the right of each domain, and long domain names show in full when you hover them.
- The Customize page no longer scrolls sideways on phones when you have an upload with a long file name.
### Improved

- **More accurate analytics:** scripts and empty browsers are treated as bots, and visits from grope.dev or your own custom domain no longer show up as referrers. The Analytics page now says days run on UTC time.

- **Connection cards stay calm when a service has trouble:** if GitHub, Steam, YouTube, Twitch, Roblox or a Discord server is slow, down or answers nonsense, its card now stays hidden instead of waiting or breaking, and we ask that service less often while it recovers.
- **Bios load cleanly with reduced motion:** for visitors who turn animations off, a typed bio now shows straight away without a page error.

## 2026-12-19

### New

- **New display name effects:** give your name a holographic foil that catches the light as you move your mouse or tilt your phone, flickering neon, molten ember, northern lights, an outline that fills in with ink, or 3D letters that turn in the light. Neon, outline and 3D use your accent color or the name's own Text color.
- **Avatar decorations:** dress up your profile picture with any of 659 Discord shop decorations, searchable by name or collection, or one of 21 new animated originals like flames, hearts, cat ears, a crown, a halo, neon, snowfall and chains. The picker shows each one on your own picture, and you can still show the decoration your Discord account wears.
- **Mouse parallax for particles:** the Particles field and Falling particles now shift as a visitor moves the mouse, near ones further than far ones, so the background feels deep. It's on for new effects; switch it with Mouse parallax in each effect's settings.
- **Any cursor file works:** upload a Windows animated cursor (.ani), a .cur or .ico file, or any picture as your custom cursor. It's resized and converted for you, and animated cursors and GIFs keep moving on your page.
- **Crop your avatar:** after you upload a profile picture, zoom in and drag it to choose which part shows. Drag the picture, scroll or use the slider to zoom, and Reset to start over.
- **More Discord badges:** the Discord status card now shows your Nitro badge (after you verify at illegal.photos/verify) and your Server Booster badge when you boost the illegal.photos server. Add the badges Discord keeps private, like Nitro tenure, boost months, Quests and gifting, under More Badges in the card's settings.
- **Discord badges:** the Discord status card shows your Discord profile badges (like HypeSquad, Active Developer or Early Supporter) next to your name. Pick which ones show under Badges in the card's settings.
- **Cursor trails:** the cursor effect can leave sparkles, stars, hearts, emoji, a rainbow ribbon or fading ghosts of your own cursor image behind your mouse, make them fall, rise or scatter, and pop a burst wherever a visitor clicks.
- **Founding premium:** everyone who signs up before paid premium launches gets premium free, forever, including premium features added later. Everyone already here is a founding member, and founding members get the Early badge.
- **Creator badge:** a new badge for featured illegal.photos creators.
- **Developer and Chief of Staff badges:** two new staff badges, for the people who build illegal.photos and lead its staff team.
- **Request a feature on Discord:** press Request a feature in #request-a-feature, fill in the short form, and your idea goes straight to staff.
- **New home page motion:** glossy black keys with little icons fly in and click onto a ball, turn over into red, white and black, then the ball opens into a ring around the live page; one chrome chain drops across the phone and down through the ring while another circles them both, they cast real shadows on the phone, and pull straight across the screen as you scroll, glowing red in the coloured sections; bright parts give off a soft glow; a liquid chrome star swings on a chain by Free vs premium; the colour shifts from section to section, cards float past at their own speed, headings streak in, list rows slide in, and a member pass with a chrome star swings down on a ball chain by the sign-up forms; it looks the same on every visit and eases off on slower computers.
- **Giveaways on Discord:** staff can run giveaways in the server. Press Enter on a giveaway to join, and press it again to leave.
- **Status ring:** turn on Status ring in Avatar (with your Discord picture) to ring it green, amber, red or grey with your live Discord status. The Discord row style can show a ring instead of the dot.
- **Discord rich presence:** the Discord status card shows what you're doing in full: up to two activities with their pictures, details, state and a progress bar or timer, and music from apps other than Spotify, like Apple Music.
- **Discord card:** shows your display name and your @username, and the whole card opens your Discord profile.
- **Discord server card:** on a computer, Join opens the invite in your Discord app, and in the browser if the app isn't there.

### Changed

- **Parallax setting renamed:** the particle depth switch is now just called Parallax, in both Particles and Falling particles.
- **Quieter editor preview:** music, background video sound and click sounds start almost silent in the Customize preview, so autoplay no longer blasts you while you edit. Visitors still hear your page at the volume you set.
- **Badge tooltips:** badge descriptions no longer end with a full stop.
- **New colours:** illegal.photos is now black, grey and red, with a touch of ice blue light on the chrome. The lime accent is gone from the home page, the link preview picture, the canvas editor, the dashboard and the OG badge. Your own page keeps the colours you picked.
- Switching between dashboard pages shows the page frame straight away instead of freezing, and pages load a little faster.
- We now measure how fast pages load for real visitors, so we can find and fix slow spots.
- The editor opens in Advanced, and remembers Simple or Advanced on each device.
- A page saved as Card stays a Card when you open the editor.
- The view counter says "1 view" instead of "1 views".
- The Discord card no longer shows the bare words online or dnd when there is no status to show.
- The waitlist is gone. Get an invite from someone with a page or ask in our Discord, and when signups are open you need no invite at all.

### Fixed

- **Number settings:** the up and down arrows on settings like particle size and speed now change the value, and the Particles panel only shows the second color when Colors is set to two-tone.
- **Music with only the mute button:** on a page without a click-to-enter screen, the music no longer sits muted. Browsers block sound until a visitor interacts, so it now starts with sound on their first click, tap or key press anywhere on the page.
- New modules now show up where you can see them in the free canvas editor, instead of below the screen where they looked broken.
- Profile picture, badges and other fitted boxes now drag all the way to the edge of the page in the free canvas editor.
- **Video uploads in Edge:** some HEVC videos stopped with "This video couldn't be converted" in Edge. When the browser's own converter fails, the upload now falls back to the built-in converter and finishes.
- Signing in takes you back to the page you were trying to open, like a template link.
- Screens under 1024px wide show the phone layout, and the editor's Desktop tab edits the desktop layout at every width.
- Scaled pages sit in the middle of tall screens like an iPad held upright.
- Save no longer sticks on "Saving…" when the connection drops, and opening the editor no longer lights up Save with nothing changed.
- Edits made while an upload finishes are kept.
- On a phone, swiping over the editor preview scrolls the page. Tap a box first to move it.
- Using your own template changes the look only, not your modules.
- Clicks count for links saved without https://, like x.com/you, and for email links.
- Chrome cards show dark text, so it stays readable on the bright metal.
- Preview music and the scrolling tab title stop when you leave the editor.
- Turning a module off no longer leaves a gap in the phone layout.
- Background video sound starts on your first tap on phones.
- Modules you turn off stay private.

## 2026-12-18

### New

- **Any audio format:** upload music as WAV, FLAC, OGG, Opus, M4A, AAC, AIFF, WMA and more. It's converted to MP3 in your browser while it uploads, so it plays everywhere.
- **Mute button only:** turn it on in Music player to show just a small speaker button instead of the full player. Music still starts after your splash.
- **Background video sound:** turn on Sound in Background to play your video's audio, with its own volume. It starts when a visitor clicks through your splash.
- **Invites from Discord:** type /waitlist in our Discord to join the line. When a spot opens, the bot DMs you an invite code.
- **Discord tickets:** press Open ticket in #open-a-ticket for a private channel with staff.
- **Discord server card:** paste an invite and your page shows the server's icon, name, online and member counts, and a Join button.
- **Falling particles:** emoji, shapes (dot, star, heart, snowflake) or your own small image drifting across your page. Mix several emoji, pick up to 120 particles, their direction, size, spread of sizes, color, opacity and speed, and add spin, sway, twinkle, fade or glow.
- **More 3D particle options:** one color, two-tone or rainbow, round particles, rising or floating motion, and a field that leans toward the mouse.
- **Home page intro:** on your first visit the home page now opens behind a short illegal.photos logo screen while it loads, then the camera shutter in the logo opens and zooms you into the site. Click or press any key to skip it; it shows once per tab, and with reduced motion on it just fades.
- **Text color per module:** every module on the card has its own Text color at the top of its settings, in Simple and Advanced. Use page color puts it back. The view counter is also easier to read on any background.
- **Discord bot commands:** /page shows anyone's page as a card in Discord, /stats shows your last 7 days. Linking Discord gives you the Member role, Premium gets the Premium role, and boosting gives you the Booster badge.

### Changed

- **Link preview settings moved:** the title, description, image and tab icon for shared links are now only on Premium → Metadata in the dashboard, not in Customize.
- **Real view count in the editor:** the view counter in the editor preview now shows your page's real total instead of 0.
- **Smoother Free canvas dragging:** boxes follow your pointer exactly while you drag or resize, then snap into place when you let go. Resizing no longer jumps, and boxes that fit their content resize from their center.
- **Better search and share previews:** links to illegal.photos now show a share image, and search engines get the site's name and each page's name, bio and picture, so pages are easier to find.
- **Spotify when nothing plays:** the Spotify card now shows a quiet "Not playing" card the same size as the playing one, so your layout no longer jumps when you stop listening. Turn off Idle card to hide it instead.
- **Discord status row style:** one line with your avatar and a status dot, what you're playing, and the game's art on the right. While you're offline it can say when you were last seen.
- **Display name:** can type itself out with a blinking cursor, and can show how long ago you joined.
- **View counter:** a plain style without the pill, the full number (7,783 instead of 7.8K), and a location after it.
- **Badges redrawn:** every badge is now a rounded metal tile with a bold stamped symbol, so they read clearly at small sizes on dark and light pages. Early is now a sunrise, Loud a speaker and Patron a crown.
- **Discord preview in the editor:** your Discord status, Spotify and avatar show live in the editor before you save, and people without a Discord avatar get Discord's default one instead of a blank.
- **Empty modules in the editor:** a module you add on the Free canvas now shows a labelled tile until it has something to show, like a picture or a username, so you can see it, click it and set it up. Visitors never see these tiles.
- **Advanced editor:** the Modules list now sits above Connections, and right-clicking the preview opens the same menu as in Simple. Social links is now first under Connections, and the arrow on a module opens and closes its settings like the rest of the row does.
- **Discord status, Spotify and Discord avatar** now come from our own Discord bot instead of Lanyard, and update within seconds. Join the illegal.photos Discord server to keep them live; you can leave the Lanyard server.

### Fixed

- **Typewriter bio:** a bio line is now always shown as plain text, exactly as typed, including characters like < and >.
- **Switched-off modules:** the saved settings of a module you turned off (its links, bio lines or tracks) are no longer included in your public page.
- **Saving in the editor after using another page:** after adding links, badges, metadata or a template on another dashboard page, going back to Customize and saving no longer wipes them. Every page now opens with your latest saved version.
- **Links on Free canvas pages:** links switched on from the Links page now show on a Free canvas page. Before, they stayed hidden and Simple mode could not add them. The Links page also tells you when your links are hidden.
- **Templates in the editor:** the Templates panel lists only your own templates. Other people's public templates no longer show there, and Delete says so when nothing was deleted.
- **Editing on a phone:** opening the editor on a phone no longer changes a layout you made on a computer.
- **Pages that failed to load:** a page no longer breaks for every visitor when a picture link is half-typed, or when one module can't run on a visitor's device (3D particles without WebGL).
- **Help search:** Enter on a result opens the article. Before, the search reopened over it and nothing could be clicked. Arrow keys keep the selection in view, and the Esc label is a button you can tap.
- **Help center on phones:** the menu closes when you tap the article you're on and opens at it, links to a section land below the top bar, and a wrong help link shows a help page.
- **Long names, links and locations:** a long display name, bio link or location without spaces now wraps inside your card instead of being cut off on phones.
- **Effects in Simple mode:** right-click empty space (or press Edit page) to open the settings of any effect that is on, or to remove it. Before, that needed Advanced mode.
- **Editor menus:** the right-click menu opens on top of an open settings panel, stays inside the window near the bottom, and works with the arrow keys. Esc closes a settings panel.
- **Send to back:** a module sent to the back stays in front of the Card instead of vanishing behind it.
- **Undo:** typing a word or dragging a slider is one undo step, so a sentence no longer uses up the history. Ctrl+Shift+Z no longer undoes twice.
- **Module settings:** text fields stop at their limit and number fields wait for a valid number, so a module no longer goes blank while you type.
- **Theme presets:** Chrome and Holo look the same whatever preset you clicked before.
- **Replay intro:** the intro plays once per click, not again on every Simple/Advanced switch.
- **Editor on a phone:** the More menu closes when you tap the preview, and the toolbar no longer jumps when you pick a box.
- **Connections:** a username is looked up once you stop typing, not on every key.
- **Home page with a keyboard:** the live previews no longer grab the keyboard, so Page Down, Space and Tab work straight away. The claim field and the Show all button show where focus is.
- **Login and sign-up screens:** buttons dim and lock while your request is sent, the links under the form are easier to tap, the password rule stays visible while you type, and the two-factor code is large and centred.
- **Music player:** an uploaded track shows its length before you press play, and the seek bar fits on very small phones.
- **Crypto addresses:** if your browser blocks copying, the address pops up so you can copy it by hand.
- **Search engines:** pages whose username starts with login, signup, verify, sandbox, dashboard or onboarding are no longer hidden from search. illegal.photos/Demo opens the demo page whatever capitals you type.
- **Dashboard overview:** the "Among the first 100% of users" note no longer shows for newer accounts.
- **Button hover:** colors fade in smoothly instead of snapping.
- **Show-password button in Edge:** the eye in the password box was black on black. It is visible now, and drop-down lists across the dashboard open dark instead of white.
- **Reset password screen:** it has a Back to log in link now. Before, the only way out was the logo.
- **Long error messages on the login screens:** a long link inside an error no longer pushes the card off a phone screen. It wraps inside the box.
- **Videos and click to enter:** on a page with a click-to-enter screen, background and banner videos now wait on their first frame and start when the visitor clicks through, instead of playing behind the screen.
- **Home page previews are silent:** the live page previews on the home page played a page's background video sound. They show the video without sound now, and no longer count as a view on that page.
- **Text color on the display name:** the Text color of the Display name module now colors the name and its glow. Before, it only changed the location and Joined lines.
- **Share previews without a picture:** a page with no avatar and no custom image showed no image when its link was shared. It shows the illegal.photos share image now.
- **Bots and view counts:** search engine crawlers and link-preview bots that load a page no longer add to its view total.
- **View count on home page previews:** the live page previews on the home page showed "0 views". They show the page's real total now.
- **Home page module list on phones:** it now shows four modules per group with a Show all button. Before, the button did nothing and the whole list showed.
- **Ctrl+Z in the editor:** undo now works wherever you last clicked in the editor, not only after clicking on the preview. Inside a text box it still undoes your typing.
- **Right-click menu in the editor:** the menu now closes when you click anywhere else on your page or press Esc. Before, it stayed open until you clicked outside the preview.
- **Free canvas on smaller screens:** on laptops, tablets and small windows, boxes ran into each other, like the avatar over your name. Your desktop layout now scales down to fit any screen 900px and wider, narrower screens show your phone layout, and small phones fit too. The editor preview does the same, so Desktop shows what a desktop visitor sees even in a small window.
- **Pages made on a phone:** a Free canvas page edited and saved from a phone kept every box at its starting height, so the avatar sat on top of the name for everyone who visited. The editor now fits boxes to their content on a phone too. If your page looks like that, open the editor and press Save.
- **Video backgrounds in Opera and Firefox:** videos saved as HEVC (iPhone clips, TikTok downloads) played only their sound there, over a plain color. Uploads are now converted to H.264 first so every browser shows them. Re-upload a video that was affected.
- **Deleting a file your page uses:** Storage now refuses to delete a file your saved page still shows, instead of leaving the page blank.
- **Animated tab title in the editor:** turning on Animated tab title now animates the editor's own browser tab while you edit, so you can see what visitors get. Before, the editor showed nothing and it looked broken.
- **Pages with Discord status:** pages showing both the Discord and Spotify (or Avatar) modules failed to load with "This page couldn't load". They load again.
- **Music in the editor:** on the Free canvas you can now press play, pause and skip on the music player without grabbing the box. Drag it by the title to move it.

## 2026-12-17

### New

- **Discord verify:** verify for our Discord server at illegal.photos/verify, so we can add you back if the server ever has to move.

- **Our Discord server:** join it from the home page, the help center or the dashboard sidebar to ask questions and talk ideas through.
- **Booster badge:** a new badge for boosting our Discord server.
- **Dashboard:** a sidebar with a page for everything, feature search (Ctrl K), and an Overview with your views, your storage and a checklist for finishing your page.
- **Analytics:** see your visitors, their devices, where they came from on a world map, and which links get clicked.
- **Links page:** add, reorder and style your social links in one place, with clicks per link.
- **45 link platforms:** plus custom links with any icon, and wallet addresses visitors can copy.
- **Template library:** publish your look, browse everyone else's, save favorites and share a template with a link. Using someone's template keeps your own content.
- **Badges page:** show, hide, reorder and recolor your badges, and see how to earn the rest. There are 21 badges, each with its own art.
- **Link previews:** set the title, description, image and tab icon people see when your page is shared.
- **Page aliases:** up to 3 extra names that lead to your page.
- **Account settings:** change your username, email or password, turn on two-factor login, sign out other devices, or delete your account.
- **Banner:** a wide image or video across the top of your card.
- **Click sound and animated tab title:** two new modules.
- **More effects:** your own cursor image, background blur and weather, name effects, more splash screen options, icon and badge glow, and borders for each box.
- **Discord:** show your Discord avatar and its decoration.
- **Location:** an optional line under your name.
- **Canvas:** select several boxes with Ctrl-click, drag them together, and lock boxes to each other.
- **Help center:** searchable guides at [illegal.photos/help](https://illegal.photos/help).
- **Suggest a feature:** send an idea from the [home page](https://illegal.photos/#suggest), no account needed.

### Changed

- New logo, and a cleaner look across the site.
- The home page now has a free canvas you can try right there.
- Log in and Sign up skip straight to your dashboard if you're already signed in.
- The home page's "Your page in three steps" builds the page step by step as you scroll.

### Fixed

- The editor's Save button no longer falls off the screen on phones.
- The invite and waitlist forms fit on phones.
- The phone on the home page waits until the live page has loaded, so a plainer version no longer flashes first.
- The free canvas on the home page moves boxes smoothly and keeps them inside the frame, and Put it back always returns every box.
- Switching the editor preview between Desktop and Phone no longer stretches your canvas boxes, and turning Free canvas back on keeps the card behind your page.
