# Auréa Beauty — Full-Stack E-Commerce Showcase

**Savneet Bedi | Independent technical project | December 2026**

[Explore the live demo](https://aurea-beauty.vercel.app) · [Read the technical project report](documentation/Aurea_Beauty_Project_Report.pdf)

![Auréa Beauty homepage](screenshots/homepage.png)

## Project overview

Auréa Beauty is a skincare e-commerce demonstration application built using an AI-assisted, incremental development approach. It combines a React frontend, Supabase authentication and PostgreSQL storage, and Vercel hosting.

## Implemented functionality

- Product catalogue, category filters and product presentation
- Customer registration and sign-in
- Shopping bag management and dynamic totals in AED
- Demo checkout through the PostgreSQL `create_demo_order` function
- Persistent order records and customer order history
- GitHub version control and Vercel deployment

## Technology stack

React 18, JavaScript, CSS, Vite, React Router, Supabase Auth, PostgreSQL, Supabase JS/RPC, Git, GitHub, Vercel, Antigravity IDE, Overleaf and LaTeX.

## Architecture

```mermaid
flowchart TD
  V[Vercel static hosting] --> B[Customer browser / React]
  B <--> S[Supabase client and APIs]
  S <--> A[Supabase Auth]
  S <--> P[PostgreSQL database]
  P --- T[profiles / products / orders / order_items]
```

[Database schema screenshot](screenshots/database.png)

## Recorded verification results

| Metric | Result |
|---|---|
| Manual functional tests | 11 passed, 4 pending |
| Verified demonstration orders | 2 |
| Product units in test orders | 8 |
| Combined test transaction value | AED 1,055 (not revenue) |
| Production deployment | Successful at time of testing |

## Screenshots

| Interface | Preview |
|---|---|
| Product collection | ![Collection](screenshots/collection.png) |
| Sign-in | ![Sign-in](screenshots/signin.png) |
| Shopping bag | ![Bag](screenshots/shopping-bag.png) |
| Demo checkout | ![Checkout](screenshots/checkout.png) |
| Order history | ![Order history](screenshots/order-history.png) |
| Deployment | ![Deployment](screenshots/deployment.png) |

## Documentation

The [35-page technical report](documentation/Aurea_Beauty_Project_Report.pdf) covers project overview, system design, implementation, testing and deployment, and results.

## Scope and limitations

This is a documentation-only portfolio repository. Application source code and deployment configuration are not distributed here. No real payments are collected or products shipped. Full email verification, mobile testing, database authorization and duplicate-order testing remain pending. The recorded tests are not a commercial security certification.
