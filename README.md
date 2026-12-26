# PeakForm Personal Training

Website **#40 of the 100 Websites Challenge** — a complete, professional
website for a personal training studio in Lahore, Pakistan.

Built by **Abdullah Mahmood**.

## What it is

A six-page personal training website for **PeakForm Personal Training**:

- **Home** (`index.html`) — hero with open-now badge, why PeakForm,
  popular programs preview, booking banner, transformation stories
- **Programs** (`services.html`) — nine programs with fixed Rs. prices
  and a filter by category (All / 1-on-1 & Groups / Weight Loss /
  Strength / Online):
  1-on-1 Personal Training (Rs. 15,000/month), Weight Loss Program
  (Rs. 12,000/month), Muscle Gain Program (Rs. 14,000/month),
  Strength & Conditioning (Rs. 10,000/month), Diet + Workout Plan
  (Rs. 8,000), Online Coaching (Rs. 6,000/month), Small Group Training
  (Rs. 7,000/month), Transformation Package (Rs. 35,000),
  Trial Session (Rs. 1,500)
- **Trainers** (`trainers.html`) — three senior trainers with
  specialties and a specialty filter: Ahmed Raza (Head Coach &
  Strength Specialist, 12 yrs), Hassan Ali (Weight Loss & Nutrition
  Coach, 9 yrs), Omar Sheikh (Online Coaching & Mobility Expert,
  8 yrs). "Book with" links pre-select the trainer on the booking page
- **Booking** (`booking.html`) — three clear steps: pick program &
  trainer, see the price live, then submit. The program price,
  extras (Nutrition Consultation Rs. 2,000, Extra Session Rs. 1,500,
  Progress Photos & Tracking Rs. 1,000) and total update live; a
  submitted booking gets a reference like `PF-XXXXXX` and a one-tap
  WhatsApp confirmation to the studio
- **About** (`about.html`) — the studio's story (founded 2019),
  three training packages: Fit Start (Rs. 10,000/month), Peak Pro
  (Rs. 18,000/month), Transformation 12-Week (Rs. 35,000 one-time);
  transformation stories (4.9★ from 720+ clients) and FAQs
- **Contact** (`contact.html`) — 2nd Floor, Plaza 12, Main Boulevard,
  Gulberg II, Lahore. Mon–Sat 6:00 AM – 10:00 PM, Sun
  8:00 AM – 2:00 PM. Studio reception 0300 456 7890,
  hello@peakform.pk, Google Maps directions, and an inquiry form

## How to run locally

No build step and no backend. Any static server works:

```bash
# Option 1 — Python (from this folder)
python3 -m http.server 8000
# then open http://localhost:8000

# Option 2 — just open index.html in a browser
```

Google Fonts (Manrope + Playfair Display) load from
fonts.googleapis.com; the site falls back to system fonts offline.

## Project structure

```text
.
├── index.html            # Home
├── services.html         # Programs + prices + category filter
├── trainers.html         # Trainers + specialty filter
├── booking.html          # Booking steps, live estimate, reference + WhatsApp
├── about.html            # Story, packages, transformation stories, FAQs
├── contact.html          # Hours, location, inquiry form
├── assets/
│   ├── css/
│   │   └── style.css     # All styles (responsive, light + dark)
│   ├── js/
│   │   └── script.js     # Menu, filters, booking form + live estimate
│   │                     # + reference + WhatsApp, inquiry form, FAQ,
│   │                     # hours highlight, open/closed badge
│   └── img/
│       ├── img-01.jpg    # Hero — training studio interior
│       ├── img-02.jpg    # Trainer coaching a client with dumbbells
│       ├── img-03.jpg    # Barbell strength training
│       ├── img-04.jpg    # Diet plan / healthy meals
│       ├── img-05.jpg    # Small group training
│       └── img-06.jpg    # Coach reviewing progress with a client
├── README.md
└── .gitignore
```

## Notes

- Bookings are front-end only: the form validates the required fields
  and shows an on-page confirmation. There is no server or database.
- Prices, trainers, hours and contact details are the studio's own
  content from the finished website — please update them here if the
  studio changes them.
- The hero "Open Now" badge is time-aware: it reads the visitor's
  clock against the opening hours above.

## Challenge

This is website #40 in Abdullah Mahmood's **100 Websites Challenge**
— one professional business website at a time, following the
"Top 100 Business Website Ideas for Pakistan" list.
