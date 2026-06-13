# Responsive Fundraising Email Templates

An HTML email development portfolio project for nonprofit fundraising campaigns. The project includes three responsive, table-based email templates and a simple portfolio landing page that links directly to each template.

This is a portfolio sample only and is not affiliated with, endorsed by, or sent by the Wikimedia Foundation.

## Templates

| Template | Purpose | Link |
| --- | --- | --- |
| Wikipedia-style Donation Appeal | Fundraising appeal with personalization, donation amount buttons, and a primary call to action. | [View HTML](emails/wikipedia-donation-appeal.html) |
| Multilingual Fundraising Update | Campaign update with reusable localized content blocks and dynamic-content style placeholders. | [View HTML](emails/multilingual-fundraising-update.html) |
| Donor Thank-you / Receipt | Transactional thank-you email with receipt details, donor support messaging, and clean hierarchy. | [View HTML](emails/donor-thank-you-receipt.html) |

Portfolio page: [index.html](index.html)

## Project Structure

```text
.
├── docs/
│   └── qa-notes.md
├── emails/
│   ├── donor-thank-you-receipt.html
│   ├── multilingual-fundraising-update.html
│   └── wikipedia-donation-appeal.html
├── screenshots/
│   └── README.md
├── index.html
└── README.md
```

## Email Development Highlights

- Table-based layouts for broad email client support.
- Inline CSS for core typography, spacing, colors, and buttons.
- Mobile media queries for readable narrow-screen layouts.
- Hidden preheader text in each template.
- Clear CTA sections and tap-friendly buttons.
- Personalization placeholders such as `{{first_name}}`, `{{donation_amount}}`, and `{{campaign_name}}`.
- Accessible reading hierarchy, descriptive link text, and text-first content that still works when images are blocked.
- Footer disclaimers identifying the work as a portfolio sample.

## Screenshots

Screenshots can be added to the [`screenshots/`](screenshots/) folder after rendering the templates in a browser or email testing tool.

Suggested screenshot filenames:

- `screenshots/donation-appeal-desktop.png`
- `screenshots/donation-appeal-mobile.png`
- `screenshots/multilingual-update-desktop.png`
- `screenshots/multilingual-update-mobile.png`
- `screenshots/donor-receipt-desktop.png`
- `screenshots/donor-receipt-mobile.png`

When screenshots are available, add them here:

```md
![Donation appeal desktop](screenshots/donation-appeal-desktop.png)
![Donation appeal mobile](screenshots/donation-appeal-mobile.png)
```

## QA Checklist

See [docs/qa-notes.md](docs/qa-notes.md) for the full QA checklist.

Portfolio QA focuses on:

- Desktop preview around a 600px email width.
- Mobile preview around 320px to 390px wide.
- Link and CTA review.
- Personalization placeholder review.
- Readability and accessibility pass.
- Basic rendering checks for Gmail, Apple Mail, and Outlook-style constraints.

## How to Preview

Open `index.html` in a browser, then select any template. The email files are standalone HTML documents and can also be opened directly from the `emails/` folder.

## Suggested GitHub Repo Description

Responsive HTML email portfolio project for nonprofit fundraising campaigns, including donation appeal, multilingual update, and donor receipt templates.

## Resume Project Bullet

Built responsive HTML email templates using table-based layouts, inline CSS, mobile-friendly structure, CTA sections, and personalization placeholders; tested layouts across screen sizes with a focus on accessibility, clean code, and consistent rendering.
