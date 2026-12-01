# Blush & Gold Bridal Photography

A one-page website for a pretend bridal photography studio. It is a pilot for a training activity. Every business detail, price and photo on the site is a placeholder.

**Live site:** https://travissiow-beep.github.io/Bride-booking-test/ (once GitHub Pages is turned on, see [Deployment](#deployment)).

## What is on the page

| Section | What it does |
|---|---|
| Hero | Headline and a "Book Your Session" button |
| About | Short introduction to the studio |
| Packages | Three packages: Petal ($1,200), Blossom ($2,400) and Everlasting ($3,800). "Choose" fills in the package on the booking form. |
| Gallery | Six placeholder photos |
| Booking Enquiry | Form with checks on every field |
| Contact | Placeholder email, phone and address |

The layout is built for phones first and changes to wider columns at 768px and above. On small screens, the menu folds into a "Menu" button.

## Booking form

All fields are required. The form checks each field when the user presses "Send Enquiry":

| Field | Rule |
|---|---|
| Full Name | At least 2 characters |
| Email | Must look like an email address |
| Phone | 8 to 15 digits; `+`, spaces and `-` are allowed |
| Preferred Date | Today or later |
| Preferred Time | Must be chosen |
| Package | Petal, Blossom or Everlasting |
| Location | At least 2 characters |
| Number of People | Whole number from 1 to 500 |
| Message | At least 10 characters |

Errors show under each field and clear as soon as the user fixes them. The cursor moves to the first field with a problem.

> **Important:** The form does not send data anywhere. When every field passes, it shows a thank-you message and clears the form. To receive real enquiries, connect it to a form service or a backend first.

## Project files

```
index.html                    The whole site: HTML, CSS and JavaScript in one file
.github/workflows/deploy.yml  Publishes the site to GitHub Pages
.claude/                      Empty folders for Claude Code agents, commands, hooks and skills
.gitignore                    Keeps .env, .mcp.json, node_modules/ and .DS_Store out of Git
```

There is no build step and nothing to install.

## Run it on your computer

Open `index.html` in a web browser. You need an internet connection for the Google Fonts and the placeholder photos from picsum.photos.

## Deployment

Every push to `main` runs the **Deploy to GitHub Pages** workflow, which publishes the repository root. You can also start it by hand from the **Actions** tab.

One-time setup: in the repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.

## Before using this for a real business

- Replace the placeholder photos, prices, email, phone and address.
- Connect the booking form so enquiries actually reach you.
- If you collect personal data from people in Singapore, check your duties under the PDPA (for example, a privacy notice and consent wording on the form).
