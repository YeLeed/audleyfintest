# Audley Travel · Fin AI Agent demo site

A demo copy of the audleytravel.com home page for trying the Fin trip-planning skill: a consultative conversation
for someone thinking about a trip. Fin shows one of the example itineraries from Audley's own website with its
day-by-day outline and guide price, offers times for a call with a specialist, and ends by passing on a full
brief. Chat to Fin from the round blue button at the bottom right, from
Request a quote or Start your journey, or by typing into the search bar at the top of the page. A Testing Guide on the
left holds 13 numbered use cases with ready-made lines, in four groups. Static files only: nothing to build or
install. Audley hosts this folder on its own infrastructure; Intercom does not host it.

## Password

The page opens with a login form. Your Intercom team sends the password separately; it is not in these files.
The page is stored encrypted with that password, so without it a visitor sees only the form: no page, no
Messenger and no test data. The browser keeps you logged in for the tab, or on the device if you tick "Remember
on this device". To change the password, ask Intercom for a new copy of the files.

## Hosting

Put `index.html` and `.nojekyll` on any static web host you already use: an internal web server, a static site
in your own cloud storage, or GitHub Pages in your own GitHub organisation. All paths are relative, so the site
runs at a domain root or under a sub-path. The login needs `https`; over plain `http` a browser will not decrypt
the page, except on `localhost`.

GitHub Pages, if that is what you use:

1. Create a new repository in your GitHub organisation. Pages works from a private repository on the GitHub Team
   and Enterprise plans; on the Free plan the repository has to be public.
2. Copy `index.html` and `.nojekyll` to the repository root and commit to `main`. `.nojekyll` is an empty hidden
   file that tells GitHub to publish the files as they are. If your upload skips hidden files, add it in the
   repository with Add file, Create new file.
3. In the repository: Settings, Pages, Build and deployment, Source: **Deploy from a branch**, Branch: `main`,
   folder `/ (root)`, Save.
4. After one to two minutes the site is at `https://<org>.github.io/<repo>/`.

To try it on one laptop without hosting it: run `python3 -m http.server 8787` in this folder and open
`http://localhost:8787/`.

## Using it

1. Enter the password. The page is a copy of the Audley home page. Request a quote and Start your journey open
   the chat; every other link opens the real page on audleytravel.com in a new tab.
2. Open the chat from the round button at the bottom right, or use the Testing Guide on the left. If the guide
   is closed, the black Testing Guide button at the bottom left opens it. It has four groups holding
   13 numbered use cases, and each use case is its own conversation. Click a group to open it, click a
   use case, then click its lines in order: each line goes into the chat box, and Enter sends it. Line 1 starts
   a new conversation. Each use case says what Fin should do. Wait for Fin's reply before sending the next line.
3. A line marked "site search" goes into the search bar at the top of the page: press Enter there and Fin
   answers in the chat. Anything else typed into the search bar goes to Fin the same way.
4. An orange tile marked "Click to fill in the form" or "Click to pick on the card" acts on the form or card
   Fin has just sent. One click fills in the form; you then press the button on the form yourself, which the
   guide outlines in orange. On a card, one click picks the option. A tile that picks a call time takes the
   first or second time on the card, because the times change with the date. If Fin has not sent a form or
   card, the same click puts a typed answer in the chat box instead. You can also fill in the form or click the
   card by hand. A line with an outlined number is something to do in the chat yourself, such as opening the
   full itinerary.
5. The groups:
   - Use cases 1 to 4, "Planning a trip": Someone with a trip in mind talks it through. Fin answers from
     Audley's own guides and builds the brief one question at a time, three at most. Then it shows one of the
     example itineraries from Audley's website, with its day-by-day outline. Whatever the visitor says about it,
     Fin's next message offers a specialist.
   - Use cases 5 to 7, "Starting from the search bar": The same assistant behind the site search. Type what
     you would type into any search box: Fin answers in conversation instead of with a list of links, and the
     conversation leads to an example itinerary.
   - Use cases 8 to 11, "Questions on the way": What visitors ask in the middle of a conversation. Fin
     answers from Audley's own facts, in words, never invents a price or a rule, and goes back to the trip, or to
     the offer of a specialist once it has shown an itinerary.
   - Use cases 12 to 13, "Passing it to a specialist": The hand-over. Fin offers a specialist once, shows
     the times a specialist is free for a call, takes the details on one form and passes on a brief, so nobody
     has to explain it all again. The call times stand in for the specialists' Microsoft 365 calendars.
6. "Start a fresh chat" clears the chat and starts again as a new visitor.

Your own wording works too: the guide lines are a starting point, not a script Fin depends on. Fin asks one
question at a time and not always in the same order, so answer in your own words if it asks something the lines
do not cover.

## Good to know

- What Fin says about a destination comes from Audley's public website as it was on 21 December 2026: 88
  destinations, each with why to go, the best time to visit month by month, the flight time, a country guide,
  experiences and example trips with their guide prices. Pictures load from Audley's own image servers. This is
  a copy, not a live feed: when the website changes, the skill's copy needs refreshing.
- The example itinerary Fin shows is one of the example trips on audleytravel.com: its title, picture, length,
  guide price and a link to its page. The day-by-day outline is the "Itinerary idea in detail" list from that
  page, with neighbouring days in one place joined into one line. Fin shows one itinerary at a time, names one
  other, and asks what the visitor would keep or change. The itinerary and what the visitor said about it go to
  the specialist in the brief. Fin does not write itineraries of its own.
- The conversation is built to reach a specialist. Fin asks at most three questions before it shows an example
  itinerary, and whatever the visitor says about the itinerary, its next message offers a specialist: a call at
  a time they choose, ideas by email, or carrying on in the chat. Someone who says they are only looking is not
  offered a call.
- For two Japan itineraries, Classic Japan tour by train and Grand tour of Japan, "See the full itinerary" opens
  the whole day-by-day itinerary inside the Messenger, and the arrow at its top left goes back to the
  conversation. Each is a help article in the Fin workspace holding Audley's own page as it read on 21 and 22
  December 2026. The articles are unlisted, the workspace's help centre is switched off, and Fin does not use
  them as a source for its answers. This works in the Messenger on a website; on other channels the link would
  go to Audley's page, as it does for every other itinerary. It is a trial for these two itineraries: the others
  can be added in the same way.
- Fin shows a picture at three moments only: in its first reply about a place the visitor names, whatever they
  asked; with each destination it suggests to someone who has not decided; and with an example itinerary.
  Everything else is in words.
- For someone who does not know where to go, Fin suggests from Audley's own picks for each month and its pages
  for each kind of trip. Which of those it puts first, and which example itinerary it shows first for a visitor,
  are rules written for this demo. They are working assumptions, to be agreed with Audley.
- In the chat Fin appears as "Audley Travel", with Audley's emblem and an "AI Agent" label after the name. The
  name, picture, colour and welcome line are settings in the Fin workspace and can be changed there.
- Fin decides for each conversation whether the trip-planning skill applies. A question that has nothing to do
  with planning a trip is answered from Audley's website content in Fin's standard style, without pictures.
- Guide prices are given per person, as the website shows them. Fin does not work out a total, state a deposit
  or confirm availability: it says the specialist confirms those.
- When a visitor asks for something only a specialist can confirm, such as a driver in place of a self-drive
  trip, a private guide or a certain kind of place to stay, Fin notes it for the specialist and does not promise
  it. That is a rule written for this demo, to be agreed with Audley.
- The call times Fin offers are made up. They stand in for the specialists' Microsoft 365 calendars: they are
  worked out from the date and Audley's opening hours, and they are the same for every destination. Choosing
  one makes no calendar entry and sends no invitation, although Fin says the call is booked. In a live set-up
  the times would come from the calendar of the right specialist, through an integration that is not part of
  this demo.
- The hand-over to a specialist is a stand-in inside the Fin workspace. No email is sent, no call is booked and
  nothing is created in Salesforce, and the reference number is made up. Fin leaves the brief as a note on the
  conversation. In a live set-up this step would create the enquiry in Salesforce with the brief attached.
- Which team an enquiry goes to (the destination's specialists when the visitor has named a destination Audley
  covers, the wider travel team otherwise) is a working assumption, to be replaced with Audley's own routing.
- The opening hours and Christmas closures Fin uses were taken from Audley's chat transcripts and contact page
  on 21 December 2026.
- The visitors named in the guide, with their email addresses and phone numbers, are made up.
- A question about an existing booking is not answered by this skill: Fin points the client to their own
  specialist or the team's phone number.
- Forms and choice cards are an early-access Fin feature, switched on for this evaluation workspace. Your
  Intercom team can say when it becomes generally available. A typed answer always works in place of a form or a
  card. A form or card closes when you type a question instead of answering it: Fin answers the question and
  sends the form or card again. One that is left unanswered closes after a few minutes; ask again and Fin sends
  a new one.
- The page adds `intercomTest=true` to its own address. That is how the Messenger shows before the workspace is
  set live, and it is harmless.
- Everything Fin knows and does lives in the Fin workspace, not in these files. If the Messenger does not appear
  or Fin stops answering, contact your Intercom team.

## Visibility

The password keeps out anyone who comes across the address. It is one shared password, so treat it as a lock on
the door and not as access control: whoever has it can pass it on. If your host has its own access control, use
that too. The page carries a `noindex` tag, which asks search engines not to list it, and its title marks it as
a demo. Anyone who opens the site with the password can chat with the Fin agent of the evaluation workspace. The
files contain no API secrets. Take the site down when the evaluation ends.

## What the page loads

- The Intercom Messenger from `https://widget.intercom.io/widget/n6fya2b5` and the EU Messenger API at
  `https://api-iam.eu.intercom.io` (workspace `n6fya2b5`, hosted in the EU). The Messenger loads its own scripts
  and images from Intercom's content delivery network (`js.intercomcdn.com`, `downloads.intercomcdn.eu`,
  `static.intercomassets.eu`), keeps a live connection open to Intercom's EU servers
  (`nexus-europe-websocket.intercom.io`, `primary-realtime-eu.intercom-messenger.com`) and shows a help article
  in a frame from `intercom-sheets.com`.
- Pictures and the home page's videos from Audley's own servers: `cdn.audleytravel.com`,
  `media.audleytravel.com` and `video.audleytravel.com`.
- The Crimson Pro and Open Sans typefaces from Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`).
  Crimson Pro stands in for the website's own serif typeface.

That is everything the page contacted when it was checked on 22 December 2026, and none of it loads before the
password is entered. The Messenger's own addresses are Intercom's to change.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The demo page, encrypted, behind the login. |
| `.nojekyll` | Empty file for GitHub Pages. Harmless on any other host. |
| `README.md` | This file. It does not need to be uploaded. |
