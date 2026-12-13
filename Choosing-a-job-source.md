Positions searches the job portals you switch on in **Settings → Job search**, as many as you like, all at once. LinkedIn and Indeed don't let other apps read their job listings, so Dossier searches these instead:

| Portal | What it covers | Key and cost |
|---|---|---|
| **JSearch** | Google for Jobs: postings from LinkedIn, Indeed, Glassdoor, Stepstone and company sites, in most countries, with their whole text. | A key from [OpenWeb Ninja's developer portal](https://app.openwebninja.com) or [RapidAPI](https://rapidapi.com/letscrape-6bRBa3QguO5/api/jsearch). OpenWeb Ninja's free plan needs no card and allows a few searches a month (its pages give 100 and 200); RapidAPI may ask for a card even for a free plan. Each page of results is one search. |
| **Adzuna** | Adzuna's own index in 19 countries. It only shares the start of each posting; Dossier fetches the rest from the posting's page. | A free app ID and key from [Adzuna's developer site](https://developer.adzuna.com/signup), with no card; your account shows its limits. The sign-up form asks for an organisation and a website: choose **Personal job search** and give a page of your own, such as your LinkedIn profile. |
| **FreeHire** | [FreeHire](https://freehire.me)'s open catalogue: mostly tech postings read straight from companies' own career pages (Greenhouse, Lever, Workday and many more), in most countries, with their whole text. It has no distance filter; see [below](#freehire). | None: no key and no account. Free for your own job search. |

Germany's Bundesagentur für Arbeit is there too, as an [unofficial portal](#bundesagentur-für-arbeit-unofficial) you switch on at your own responsibility.

Each portal keeps its own key, and a key only ever goes to its own portal. **Test connection** on each one checks it. The setup guide's Job search step lists the portals that cover your country and lets you tick several.

## More portals

**Settings → Job search → Browse portals** lists more portals from Dossier's catalog, by country and kind of work. Each one there was reviewed before it was listed: it has an official API or a public feed, or terms that allow it, and reaches only its own hosts. Each says whether it's free or needs a key, and links its terms. **Add** shows every host it reaches first. The catalog's configs are public, and anyone can propose one: see [dossier-portals](https://github.com/AienTech/dossier-portals).

The catalog's portals so far, besides the built-ins:

| Portal | What it covers | Key |
|---|---|---|
| **Greenhouse**, **Lever**, **Ashby** | The job boards of companies you choose that hire with them, with whole postings. | None. List the companies' boards under the portal in Settings → Job search; see [below](#company-boards). |
| **Remote OK** | Remote jobs, mostly tech: its newest postings. | None |
| **Remotive** | Remote jobs, published a day after Remotive gets them. | None |
| **Himalayas** | Remote jobs, searched by keyword and by the countries each can be done from. | None |
| **Jobicy** | Remote jobs: its newest hundred. | None |

Each posting from Remote OK, Remotive, Himalayas and Jobicy credits its portal and links to its page there, as their terms ask.

**Add portal** takes a portal config from a file or a link, such as one you wrote yourself. Before it's added, Dossier shows what it is, every host it reaches and what it asks for, and warns that it isn't reviewed. It can only reach those hosts, and never an address on your own network.

A portal you added stays as it is until you update it. When the catalog has a newer version, its card says **Update available** with what changed; a version that reaches a new host is installed only after you approve that host. The built-in portals update the same way between releases. If the catalog withdraws a portal, for example because its terms changed, Dossier pauses it, so nothing searches it, and says why until you remove it or choose to keep searching it.

### Company boards

Greenhouse, Lever and Ashby search the job boards of the companies you list, not the whole site. Under the portal in **Settings → Job search**, enter one board a line: its name, such as `airbnb` in `boards.greenhouse.io/airbnb`, or a link to it, up to 25. **Test connection** reads each and names any it can't. Lever boards on its EU host (`jobs.eu.lever.co`) aren't covered yet.

### Portals read whole

Remote OK, Remotive, Jobicy and the company boards can't be searched, so Dossier reads them whole, from your server, and matches them there; your search isn't sent to them. A posting is kept when every word of your search is in its title or company, it's in the place you entered (or remote), it's recent enough, and it can be done from your country: one that names only other places ("USA only", "Berlin, Germany") is left out, and one that names none or says anywhere stays. Each is read at most as often as its terms ask, and one download serves every search until then: Remote OK and Jobicy once an hour, Remotive every six hours, a company board every half hour. A board that can't be read is skipped, and the search's progress names it.

## Searching

The search starts from your profile's city, country and current role; change the place, radius (10 to 200 km, or Any distance), how recent and Remote only as you like. A portal without a distance filter, such as FreeHire, ignores the radius, and the form says which ones do. A search asks every portal switched on that lists jobs in its country, four at a time, in the background: the progress bar shows each portal, and hovering it says how each one did. A portal that doesn't cover the country is skipped, saying so; one that fails or is out of searches doesn't stop the rest, and **Try again** asks it once more. **Show more** asks each portal for its next page.

**Pays at least** leaves out postings that pay less: an amount a year, in the currency of the country you search in. A posting whose range starts under it never enters Positions and isn't scored, in the job agent's searches too. Three choices come with it: keep a posting whose range reaches the amount only at its top (off to start), keep one that says no salary (on, since most don't), and keep one in another currency (on, since nothing is converted).

## Positions

Every posting a search finds lands in **Positions** once, whichever search and portal found it, marked **New** until you open it or do something with it (**Mark all as seen** clears them). The same job on several portals is one posting, "also on Adzuna", with the whole text and salary from whichever portal has them, and **Open posting** goes to the employer's own page when one of them links to it. Dossier only merges what's clearly the same job: the same company, and the same apply link, or the same title in the same city, or a very similar title and text. It never merges across companies, cities or levels (Junior, Senior, Lead). If it got one wrong, **Not the same job** shows them apart again for good.

The bar at the top shows the last search, and **Edit search** opens it to change and run again. The tabs say where postings stand (All open, New, Saved, Applied for, Dismissed and Archive). The filters narrow them: the search that found them (or **the job agent**), the portal, how recently they were posted, how much of what they ask for your profile covers (**Covers**), the fit estimate (**Estimate**, at least 50 to 90) and the salary (**Salary**, which hides a posting whose range starts under the amount; one without a salary as numbers, or in another currency, stays shown and says so). **Best fit** lists the postings that cover the most first; **Newest** lists the most recently found first. A scored posting shows a ring with how many of its requirements your profile covers, "5/7", and under it a small number: the fit estimate out of 100, the scoring model's own total, with what made it up in the posting's details (see [Scoring postings](Choosing-an-AI-provider#scoring-postings)). Coverage comes first: Best fit sorts by it, and the job agent's cut-off uses it. Every search is kept until you remove it, so going back to one, or reloading, doesn't spend another search; removing a search leaves what it found in Positions.

A posting you dismiss never comes back, from any search on any portal. On the Dismissed tab, its panel takes a reason, such as "agency role", which its row shows; **Bring back** clears it.

**Add a position** puts in a job you found elsewhere: title, company, link, place and salary, with the posting's text if you have it. It's kept under Saved as "Added by you", and nothing goes to an AI model. **Start application** works from it as from any posting.

## Employers you never want to see

**Settings → Job search → Leave out these employers** takes up to 100 names, one a line. A posting whose company matches one is dropped as a portal answers, so it never enters Positions, and neither the job agent nor Claude scores it. A name matches whole words, whatever the case, accents or punctuation: "Deloitte" also leaves out "Deloitte Consulting GmbH", and "EY" doesn't leave out "Honeywell". A search says how many it left out, with a link to the list.

Postings from those employers already in Positions are hidden in All open, New and the Archive, and a search you open again doesn't list them; what you saved, applied for or dismissed stays where you put it. Nothing is removed: take a name off the list and the postings Dossier kept come back at once, while the ones a search dropped come with the next search. The list is saved with your settings, so it's in an export, and nothing about it leaves your server.

## The Archive

A posting you don't save, apply for or dismiss moves to the **Archive** tab 30 days after a search last found it; change that to 14, 60 or 90 days in **Settings → Job search**. Opening or scoring a posting doesn't count as doing something with it. The Archive has the same filters. If a search finds an archived posting again, it stays there, marked **Still listed** with when.

In the Archive, **Move back** puts a posting back in Positions, and **Remove** takes it out of Dossier for good: no search brings it back. Select several to move back or remove them at once, or **Remove all** (it asks first). Nothing is ever removed on its own, and a posting keeps its score in the Archive.

You can also set the portals and their keys with the `DOSSIER_JOBS_SOURCE`, `DOSSIER_JSEARCH_*` and `DOSSIER_ADZUNA_*` [environment variables](Environment-variables); what's saved in Settings wins.

## FreeHire

[FreeHire](https://freehire.me) is an open-source catalogue that reads postings from companies' own career pages and leaves out reposts of the same job. Dossier uses its public search, which needs no key and gives each posting's whole text, so a posting is ready to score or start an application from at once.

- It has no distance filter. The place you enter puts postings there first, and the rest of the country follows.
- The job agent can search it.
- Its free use, without a key, is for your own job search: a Dossier you run for yourself. If you host Dossier for other people, FreeHire's [terms](https://freehire.me/terms) ask for one of its API plans.
- If you run your own FreeHire, set `DOSSIER_FREEHIRE_URL` to its address, such as `https://jobs.example.com`, and Dossier searches it instead of freehire.me.

## Bundesagentur für Arbeit (unofficial)

Germany's federal job board, with whole postings, free and without a key. It has no official API: Dossier searches it through the access the agency's own job search uses, without the agency's permission, and the agency's [terms of use](https://www.arbeitsagentur.de/datei/nutzungsbedingungen_ba036575.pdf) don't allow automated access. It can also change or stop working without notice.

So it's your own choice, made knowingly:

- When you switch it on in **Settings → Job search** or the setup guide, Dossier shows that note, and switches it on only once you tick **I understand, and choose this source myself**. If you chose it before Dossier 1.9.0, or with `DOSSIER_JOBS_SOURCE=arbeitsagentur`, it isn't searched until you tick the note. With the environment variable, the note is also written to the log when Dossier starts.
- The [job agent](#job-agent) never searches it, since it searches on its own.
- Each posting links to its ad on arbeitsagentur.de, next to the employer's own link when it has one.
- `DOSSIER_JOBS_ARBEITSAGENTUR=off` takes it out of Dossier altogether: Settings doesn't offer it, a saved choice counts as Off, and saved postings from it don't fetch their text any more.

## Job agent

The job agent is off until you turn it on in **Settings → Job agent**. Give it up to three searches, each with a name and the same fields as a search in Positions, the hour it runs, and how much of a posting's requirements your profile must cover for it to wait for you (any, at least half, at least two thirds, or all of them); a search can be turned off without deleting it. Once a day after that hour, in your time zone, each search that's on asks every portal switched on that covers its country for the first page of results, the Bundesagentur für Arbeit excepted. What they find lands in Positions, marked **Found by the agent** with the search's name. The agent drops the postings you saved, dismissed, applied for or archived and the ones it has seen before, and scores the newest of the rest against your profile; what it doesn't score stays in Positions unscored.

In Positions, **Found by → the job agent** shows what it found, best fit first. A posting that lists no requirements is never drafted on its own. **Prepare draft** on a posting it scored writes a tailored resume and cover letter the way New application does. With **Prepare drafts on its own** on (it's off by default), a run does that for its best postings. The **Agent** screen has three tabs: **Drafts to review**, **Best finds** (what it scored that covers enough of the requirements) and **Skipped**, which says why each posting was left out: under your cut-off, past the run's scoring limit, already in Positions, or dismissed earlier. A posting skipped for the limit is scored on a later run. A draft waits under Drafts to review, out of Applications, until you **Approve** it; it's then an ordinary Draft application. **Dismiss** deletes the draft, if there is one, and the posting never comes back. Nothing is ever sent.

It stays within the limits of a free plan: one request per search to each portal, never a second page, at most three requests to each portal in any 24 hours, failed ones included (a run waits until all its searches fit; **Run all now** goes at most once an hour), and at most 15 postings scored and 3 drafts a run, across all searches, by default (up to 30 and 10). On JSearch's free plan, that's at most about 90 of your 200 searches a month. A posting you scored yourself keeps its score and costs the agent nothing. It runs in the app's process, so run one instance of Dossier.
