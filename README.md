# pawguild_overview

# PawGuild

**An operations platform for dog daycares, boarding facilities, and groomers.**

PawGuild gives pet-care staff one place to manage bookings, animal care, schedules, and billing. The staff app is working and in active development. It has not launched yet.

> The source code is private. This page is an overview of the product.

## Why I'm building it

I've worked at two dog daycares and used this kind of software on the job. PawGuild is built around how a real day runs: busy drop-offs, medication times, groomer schedules, and pick-ups that need an accurate bill.

## What it does today

**Bookings and stays**
- Daycare, boarding, and grooming reservations, including repeating bookings
- Capacity limits and kennel assignments
- Guided check-in with vaccination checks
- Check-out review with a care summary and invoice status

**Animal care**
- Customer and pet records
- Medication schedules and daily care logs
- Incident reports with follow-up

**Team**
- Staff schedules and a daily grooming schedule
- 10 staff roles, each with its own permissions
- In-app alerts for overdue medication, missing vaccinations, and more

**Billing and reports**
- Invoices, payment records, deposits, credits, and refunds
- Prepaid daycare packages and monthly memberships
- Sales, payment, balance, and occupancy reports with CSV export

## Screenshots

_Coming soon._

## My role

I'm the only person on this project. I define the scope, requirements, and priorities, and I direct Claude Code, which writes the code.

## Tech stack

| Area | Tools |
|- - - | - - - |
| Web app | React, TypeScript, Vite |
| API | Node.js, Fastify, TypeScript |
| Database | PostgreSQL |
| Testing | Vitest, Playwright |

The project has more than 300 automated tests, including full browser tests and accessibility scans. Each business's data is kept separate at the database level.

## What's next

- Waitlists
- Pet photos
- More reports

## Contact

**Tara Walsdorf**
[LinkedIn](https://linkedin.com/in/tara-walsdorf) | tgwalsdorf@gmail.com
