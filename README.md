# JobSprint

JobSprint is a mobile-friendly web app for shortlisting job listings from LinkedIn, Naukri, and other sources. It extracts the title, company, link, and source from shared text, lets you review the result, and sends the entry to a Google Sheets webhook.

[Open the live demo with a sample listing](https://pradeepvpk.github.io/jobsprint/?title=Backend%20Engineer%20at%20Acme&url=https%3A%2F%2Fwww.linkedin.com%2Fjobs%2Fview%2F1234567890%2F)

## Try it locally

```sh
git clone https://github.com/PradeepVPK/jobsprint.git
cd jobsprint
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000/). To preview the share flow without a mobile device, use this [sample listing](http://localhost:8000/?title=Backend%20Engineer%20at%20Acme&url=https%3A%2F%2Fwww.linkedin.com%2Fjobs%2Fview%2F1234567890%2F). The form should show **Backend Engineer**, **Acme**, and **LinkedIn**.

To save entries, configure your Google Apps Script web app URL in **Settings**. The app sends a JSON body as `text/plain` with `date`, `title`, `company`, `url`, `status`, `source`, and `notes`. The Apps Script web app is a separate dependency.

## How it works

- The [web app manifest](manifest.webmanifest) registers JobSprint as a share target on supported browsers when installed.
- The [parser](parse.js) handles common job-sharing formats and leaves ambiguous fields editable.
- The [service worker](sw.js) caches the interface. The app stores pending submissions in the browser and retries them when connectivity returns.
