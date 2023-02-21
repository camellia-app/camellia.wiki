Camellia's Privacy Policy describes how Camellia collects, uses, and shares your personal data.

## Personal Data We Do Not Collect

We do not collect this data and never will:

- We do not track links you visit
- We do not track actions you perform on websites you visit
- We do not collect your bookmarks (their names and links)
- We do not know about your account data you are authenticated in your browser (your name and email address)

## Personal Data Camellia Collects from You

We strive to collect only the personal data that we need to improve overall experience of our users. All data we collect is depersonalised, it means it's impossible to use the data we collect to identify you as a person. We do not share collected information with third-parties.

### Chrome Web Store

When you visit our listing in Chrome Web Store the store will collect some information about you, and in our publisher dashboard we will be able to browse some depersonalised information about our users:

- **Weekly users over time.** This is a line chart that shows dynamic of installations amount over the time
- **Weekly users by region.** A column chart that shows what countries use the extension most
- **Weekly users by language.** A column chart that shows what languages our users do understand
- **Weekly users by OS.** A column chart that should what operating systems our users use
- **Daily users by item version.** This is a stacked column chart that shows what version of the extension our users used at specific days
- **Enabled vs. disabled.** A pie chart showing how much users enabled and disabled the extension in their browsers

All this data stored on Google's side, so they may access your information. For more information please read "[Google Privacy Policy](https://policies.google.com/privacy)".

### Google Analytics

We don't have Google Analytics in Camellia installed yet. But we plat to do this later to see how people use the extension and its features to understand our users better. For example, analytics will help us to decide some changes in application design. 

### Sentry

Sentry is a service we use to collect information about errors, it also allows us to measure performance of the app. When you launch Camellia and perform there some actions we collect some performance metrics, and when some error happens we receive automatic error report. All these events may contain following information about you:

- **Extension version**
- **Event date and time**
- **Browser name and version**
- **Operating system name and version**
- **IP address.** We use IP address only to determine amount of users affected by an error or a performance issue
- **Error details.** It includes an error message and a code that produced the error

Since error reports collected by Sentry may contain IP addresses we limit access to error reports in Sentry to core maintainers only and we don't share such information with third-parties. 

All this data stored on Sentry's side, so they may access your information. For more details please read "[Sentry Privacy Policy](https://sentry.io/privacy/)".

### Cloudflare

Cloudflare is a content delivery network service we use to host some services that require executing code on server-side.

Currently there is only one service deployed called [Unsplash Bridge](https://github.com/camellia-app/unsplash-bridge). This service picks random photos from Unsplash collections. Unsplash Bridge also uses Sentry to track errors. 

#### What Cloudflare May Know About You

All the data that's possible to determine via network request:

- IP address
- Metadata (headers) your browser sends automatically:
   - Browser name and version
   - Operating system name and version
   - Language you set in your browser

#### What Data Camellia Maintainers Can Access From Cloudflare

We can't access such information directly. We only have depersonalised chart dashboards about out users. For example, IP address is used to draw charts about geographical spread of people use deployed services, but we can't list IP addresses of our users and get some information about their activity.

#### Cloudflare Privacy Policy

All this data stored on Cloudflare's side, so they may access your information. For more details please read "[Cloudflare Privacy Policy](https://www.cloudflare.com/en-gb/privacypolicy/)".

### Unsplash

Unsplash is a photo stock service with permissive license. When you launch Camellia for the first time it will be opened with random photo background loaded from Unsplash. Please read "[Unsplash Collection](https://github.com/camellia-app/camellia/wiki/Unsplash-Collection)" article to know more about how we use Unsplash.

#### What Unsplash May Know About You

All the data that's possible to determine via network request:

- Your IP address
- Metadata (headers) your browser sends automatically:
   - Browser name and version
   - Operating system name and version
   - Language you set in your browser

#### What Data Camellia Maintainers Can Access From Unsplash

We are pretty limited to available information about our users:

- How many times API was used
- How many times photos were displayed as a background
- How many times photos were downloaded. It's pretty confused concept covered in "[Guideline: Triggering a Download](https://help.unsplash.com/en/articles/2511258-guideline-triggering-a-download)". To be short: when you configured Camellia to pick random photo from Unsplash collection you will receive random photo every 12 hours, and when your old photo changed with new, it's counted as a download.

We can't access slices about how some categories of users used our Unsplash integration (e.g. there are no ways to access geographic and language slices).

#### Unsplash Privacy Policy

All this data stored on Unsplash's side, so they may access your information. For more details please read "[Unsplash Privacy Policy](https://unsplash.com/privacy)".