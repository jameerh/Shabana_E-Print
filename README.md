# Shabana E-Print

A complete mobile-to-counter **E-Print & Document Management System** built for **Shabana Multi Service, Jath** (and adaptable to multi-shop cyber cafes / CSC centers). Customers scan a QR code, upload PDFs or photos, preview/merge ID cards, pay via UPI or Cash on Delivery, and receive a live print token while the shop desktop agent handles printing, analytics, and file cleanup.

## Key Features

### Customer Web App (`src/`)
- **Multilingual UI:** Instant switching between **Marathi (`mr`)**, **Kannada (`kn`)**, and **English (`en`)** with PWA support (`vite-plugin-pwa`).
- **PDF Studio & Page Controls (`FileStudioModal`):** Automatic page counting (`pdf-lib`), page rotation, and reordering before upload.
- **ID Card / 4-Photo A4 Merger (`IdCardMergerModal`):** Arrange up to 4 ID card sides/photos onto a single print-ready A4 sheet.
- **Flexible Payment & Token Gate:** Supports **UPI** (generic `upi://pay`, PhonePe, Paytm, GPay links, dynamic QR code, and Copy UPI ID fallback) and **Pay at Counter (COD)**. UPI jobs wait in `awaiting_payment` until verified, keeping unpaid jobs out of the counter queue.
- **Live Tracking & Pickup Info:** Real-time job status updates, shop address with Google Maps directions, and post-print Google Review link.

### Supabase Backend (`supabase/`)
- **Database & Storage:** PostgreSQL tables (`print_jobs`, `print_settings`, `upi_payments`, `service_submissions`) with Row Level Security (RLS), sequential token generation, and private `print-files` storage.
- **Automated UPI Verification (`upi-notify` / `eprint-push`):** Matches incoming Soundbox / NotifyHook UPI credit notifications by exact amount (and optional payer tie-breaker) to mark jobs `paid` automatically.
- **Admin & Service Intake Functions (`eprint-admin`, `submit-service-docs`, `cleanup-expired-docs`):** Rate-limited admin API, service document submissions, and automatic expiry cleanup.

### Desktop Counter Agent (`print-agent/agent.py`)
- **Live Counter Queue:** Polls `pending_approval`, `paid`, and `printing` jobs per shop (`shop_id`) with one-click **Approve & Print**, **Download & Edit**, extra edit charges, and WhatsApp customer notification.
- **Smart Printer Routing & Auto-Print:** Routes B&W/Color and Single/Double-sided jobs to separate Windows printers via `SumatraPDF`, with optional **Auto-Print Paid Jobs**.
- **Telegram Integration & Analytics:** Sends new-job alerts with inline Approve/Cancel buttons, daily 9 PM collection summaries, CSV/PDF reports (`reportlab`), and 24-hour file auto-cleanup.

### Companion Service Docs Guide (`docs-guide/`)
- Multilingual document checklist and guided intake app for government and citizen services.

## Tech Stack
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, `pdf-lib`, `qrcode`, `lucide-react`
- **Backend:** Supabase (PostgreSQL, Storage, Deno Edge Functions)
- **Desktop Agent:** Python 3, Tkinter, `supabase-py`, Pillow, ReportLab, SumatraPDF
