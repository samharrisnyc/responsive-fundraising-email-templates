# Responsive Fundraising Email Templates

An HTML email development portfolio project for nonprofit fundraising campaigns. The project includes three responsive, table-based email templates and a simple portfolio landing page that links directly to each template.

These templates are intentionally simple because production HTML emails need broad email-client compatibility. The layouts prioritize reliable tables, inline CSS, readable content hierarchy, and responsive behavior over web-app style complexity.

CTA links route to a local demo action page so the portfolio remains self-contained.

Portfolio sample only. Not affiliated with or sent by the Wikimedia Foundation or any related organization.

## Templates

| Template | Purpose | Link |
| --- | --- | --- |
| Nonprofit Donation Appeal | Fundraising appeal with sample donor data, donation amount buttons, and a primary call to action. | [View HTML](emails/nonprofit-donation-appeal.html) |
| Multilingual Fundraising Update | Campaign update with reusable localized content blocks and dynamic-content examples. | [View HTML](emails/multilingual-fundraising-update.html) |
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
│   └── nonprofit-donation-appeal.html
├── assets/
│   └── screenshots/
│       └── .gitkeep
├── demo-action.html
├── index.html
└── README.md
```

## Email Development Highlights

- Table-based layouts for broad email client support.
- Inline CSS for core typography, spacing, colors, and buttons.
- Mobile media queries for readable narrow-screen layouts.
- Hidden preheader text in each template.
- Clear CTA sections and tap-friendly buttons.
- Realistic sample donor and campaign data for screenshot readability.
- ESP personalization planning for fields such as first name, donation amount, receipt details, campaign name, donor segment, and campaign goal.
- Accessible reading hierarchy, descriptive link text, and text-first content that still works when images are blocked.
- Nonprofit fundraising context across appeal, update, and donor receipt examples.
- QA notes for portfolio review and production-style testing habits.
- Footer disclaimers identifying the work as a portfolio sample.

## Screenshots

Screenshots can be added to the [`assets/screenshots/`](assets/screenshots/) folder after rendering the templates in a browser or email testing tool. A `.gitkeep` file is included so the folder appears in GitHub before screenshots are captured.

The email templates use realistic sample values in the visible content so screenshots are readable in a portfolio review. In production, those values would connect to ESP personalization and dynamic content variables, such as first name, donation amount, receipt ID, campaign name, donor segment, and campaign goal.

This project still demonstrates personalization planning, donor receipt fields, and campaign segmentation; the sample values are included only to make previews and screenshots look polished.

Suggested screenshot filenames:

- `assets/screenshots/homepage-desktop.png`
- `assets/screenshots/homepage-mobile.png`
- `assets/screenshots/donation-email-desktop.png`
- `assets/screenshots/donation-email-mobile.png`
- `assets/screenshots/multilingual-email-desktop.png`
- `assets/screenshots/multilingual-email-mobile.png`
- `assets/screenshots/receipt-email-desktop.png`
- `assets/screenshots/receipt-email-mobile.png`

When screenshots are available, add them here:

```md
![Homepage desktop](assets/screenshots/homepage-desktop.png)
![Donation email desktop](assets/screenshots/donation-email-desktop.png)
![Multilingual email desktop](assets/screenshots/multilingual-email-desktop.png)
![Receipt email desktop](assets/screenshots/receipt-email-desktop.png)
```

## QA Checklist

See [docs/qa-notes.md](docs/qa-notes.md) for the full QA checklist.

Portfolio QA focuses on:

- Desktop preview around a 600px email width.
- Mobile preview around 320px to 390px wide.
- Link and CTA review.
- Sample donor data and personalization mapping review.
- Readability and accessibility pass.
- Basic rendering checks for Gmail, Apple Mail, and Outlook-style constraints.

## What I Would Test in Production

- Gmail, Apple Mail, Outlook desktop, Outlook web, and common mobile mail clients.
- Mobile widths around 320px, 375px, and 414px.
- Dark mode color handling and contrast.
- CTA links, preference links, unsubscribe links, and tracking parameters.
- Image blocking behavior, even though these samples are text-first.
- Personalization fallback values for merge fields.
- Accessibility and readability, including heading order, link clarity, tap targets, and color contrast.

## How to Preview

Open `index.html` in a browser, then select any template. The email files are standalone HTML documents and can also be opened directly from the `emails/` folder.

## Suggested GitHub Repo Description

Responsive HTML email portfolio project for nonprofit fundraising campaigns, including donation appeal, multilingual update, and donor receipt templates.

## Resume Project Bullet

Built responsive HTML email templates using table-based layouts, inline CSS, mobile-friendly structure, CTA sections, realistic sample donor data, and planned ESP personalization fields; tested layouts across screen sizes with a focus on accessibility, clean code, and consistent rendering.
