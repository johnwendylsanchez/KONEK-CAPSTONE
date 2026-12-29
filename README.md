<img width="1531" height="672" alt="image" src="https://github.com/user-attachments/assets/c0b2ad6c-9278-4943-adff-29479f2c38e6" /> <img width="902" height="632" alt="image" src="https://github.com/user-attachments/assets/0c0a8f9a-d2f6-4737-9ce4-8b2790193af9" />

# KONEK — Community Outreach Network

A role-based disaster preparedness and relief coordination web application for **Barangay Basak Pardo, Cebu City** (*University of Cebu — CCS Capstone 2026*). Built as a lightweight, single-file frontend powered by **Supabase** for authentication, live data storage, and backend RPC stats.

## Features

* **Public Landing Page**
  * Displays the live emergency warning signal banner (`settings.signal`) and public statistics (`Total Registered`, `Registered Residents`, `Active Volunteers`, `Aid Requests Fulfilled`).
  * Role selector cards for **Resident**, **Volunteer**, **Donor**, and **Barangay Admin**.
* **Resident Portal**
  * Account registration (with Purok/address) and PIN-based login.
  * **Overview:** View barangay community alerts and personal aid requests with status tags.
  * **Preparedness Guides:** Expandable guides covering *Typhoon Preparedness*, *Flood Response*, *Earthquake Safety*, and *First Aid Basics*.
  * **Request Aid:** Submit requests for *Food Packs*, *Drinking Water*, *Medicine*, *Blankets*, or *Hygiene Kits* with quantity and details.
* **Volunteer Portal**
  * Self-registration (auto-generates a `VOL-2026-XXXX` volunteer ID) and PIN login.
  * **Overview & My Tasks:** View task metrics (*Tasks Completed*, *Residents Assisted*, *Active Tasks*), mark assigned (`Matched`) requests as **Done**, and review completed history.
* **Donor Portal**
  * Self-registration and PIN login.
  * **Overview:** Track urgent barangay supply needs via stock-vs-target progress bars and view recent donations.
  * **Donate:** Pledge items from the inventory list to drives (*Typhoon Relief Drive* or *Post-Flood Recovery Aid*) and track pledge status.
* **Barangay Admin Command Center** *(login-only; accounts issued by the barangay)*
  * **Overview:** Summary cards for active aid requests, active volunteers, pending donations, and registered residents, plus recent requests, inventory summary, and volunteer availability.
  * **Aid Requests:** Assign active volunteers to `Pending` requests (updating status to `Matched`).
  * **Donations:** Mark pledges as **Received**, automatically adding the donated quantity to the barangay inventory count.
  * **Alerts:** Update the active emergency signal banner and publish community alerts (*Warning*, *Info*, or *All clear*).
* **UI & Accessibility**
  * Responsive layout with mobile safe-area inset support and automatic light/dark mode (`prefers-color-scheme` and `data-theme="dark"`).
  * Uses **DM Serif Display** and **DM Sans** from Google Fonts.

## Tech Stack

* **Frontend:** Single-file HTML5, CSS3 (custom properties, Grid/Flexbox), Vanilla JavaScript
* **Backend & Database:** Supabase (`@supabase/supabase-js@2.58.0` via CDN)
* **Authentication:** Supabase Auth (name normalized to `<slug>@konek-basakpardo.com` paired with a 6+ digit numeric PIN)
* **Typography:** Google Fonts (`DM Sans`, `DM Serif Display`)

## Supabase Schema & Requirements

The app expects the following tables, RPC function, and Auth setting in your Supabase project:

| Object | Type | Expected Columns / Notes |
| :--- | :--- | :--- |
| `profiles` | Table | `id`, `name`, `role`, `purok`, `vid`, `status` (defaults such as `Active` for volunteers) |
| `requests` | Table | `id`, `resident_id`, `resident_name`, `item`, `qty`, `status` (e.g., `Pending`, `Matched`, `Done`), `volunteer_id`, `volunteer_name`, `created_at` |
| `donations` | Table | `id`, `donor_id`, `donor_name`, `item`, `qty`, `drive`, `status` (e.g., `Pledged`, `Received`), `created_at` |
| `inventory` | Table | `item`, `have`, `need` |
| `alerts` | Table | `id`, `level` (`y`, `b`, or `g`), `message`, `created_at` |
| `settings` | Table | `key`, `value` (uses `key = 'signal'` for the emergency banner) |
| `public_stats` | RPC Function | Returns counts for `residents`, `volunteers`, `donors`, and `fulfilled` |

* **Auth Configuration:** Email confirmation must be **disabled** in Supabase Auth settings so newly registered users receive an active session immediately.

## Project Structure

```text
├── index.html          # Complete single-file KONEK frontend (markup, styles, and Supabase logic)
└── README.md           # Project documentation
```

## How to Run

1. Clone or download the repository.
2. *(Optional)* If using your own Supabase project, replace the project URL and publishable key in `supabase.createClient(...)` inside `index.html`.
3. Open `index.html` directly in a browser, or serve it locally (for example, with VS Code Live Server or `python -m http.server`).
