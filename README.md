
# 📄 DocuForge Website
### Powered by RazaZaidi.AI

**Your documents. Your control. Your privacy.**

The official marketing website and private analytics dashboard for **[DocuForge](https://docuforge-download-hub.vercel.app/)** — a Windows desktop application designed to make PDF and document management simple, powerful, and accessible.

DocuForge embraces an **offline-first philosophy**, giving users access to essential document utilities without relying on online conversion services.

This repository contains the public-facing website, dynamic Windows download integration, and a secure admin analytics dashboard.

---

## ✨ Highlights

- 🎨 **Modern Website Experience** — Premium UI with smooth animations and responsive layouts.
- 📥 **Dynamic Download System** — Automatically fetches the latest Windows release from GitHub.
- 📊 **Private Analytics Dashboard** — Monitor download button interactions and release statistics.
- 🔐 **Role-Based Access Control** — Admin-only analytics protected by server-side authorization.
- 📈 **Interactive Analytics** — Daily and monthly charts, version statistics, and date filtering.
- 📁 **CSV Export** — Export analytics data for further analysis.
- 🛡️ **Privacy-Focused Tracking** — Anonymous download-button click tracking without IP addresses or personal identifiers.
- ⚡ **Optimized Experience** — Motion-powered interactions and responsive design.

---

## 🌐 Website Pages

| Route | Description |
|---|---|
| `/` | Landing page with Hero, Features, How It Works, Product Showcase, Download, and About sections |
| `/privacy` | Privacy policy explaining DocuForge's offline-first approach |
| `/about` | Project information and RazaZaidi.AI |
| `/admin` | Private analytics dashboard |
| `/auth` | Authentication and account creation |

---

## 📥 Smart GitHub Release Integration

DocuForge eliminates hardcoded download information.

Instead, the website dynamically retrieves the latest Windows release from the GitHub Releases API.

**Repository:** [DocuForge.exe](https://github.com/rsyedmuhammad428-cmd/DocuForge.exe)

### How It Works

1. Fetches the latest published GitHub release.
2. Detects the actual downloadable asset.
3. Retrieves the release version and exact filename.
4. Displays the real file size.
5. Retrieves the verified GitHub download count.
6. Updates download links across the website automatically.

**Fallback mechanism:** If no release is available or GitHub cannot be reached, users are redirected to the official [GitHub Releases page](https://github.com/rsyedmuhammad428-cmd/DocuForge.exe/releases).

### Download Integrity

Implemented in `src/lib/installer.ts` and verified through `src/test/installer.test.ts`.

The download system follows two important rules:

- Always link to an actual published release asset.
- Clearly label ZIP archives as **ZIP archives**, never misrepresenting them as EXE installers.

### Anonymous Click Analytics

Every download-button interaction records one anonymous event in the `download_clicks` database table.

Tracked information:

- Button placement (`navbar`, `hero`, `download`, `footer`)
- Release version
- Website page
- Click event

**Privacy:** No IP addresses, personal identifiers, or user-tracking profiles are collected by this analytics system.

---

## 📊 Admin Analytics Dashboard

A dedicated dashboard provides insights into website download activity and GitHub release performance.

### Dashboard Features

| Feature | Description |
|---|---|
| Total Clicks | All-time download-button interactions |
| Today's Activity | Daily click statistics |
| Date Range Analytics | Filter activity by selected dates |
| GitHub Downloads | Verified release download counts |
| Daily Charts | Visualize daily activity |
| Monthly Charts | Analyze monthly trends |
| Version Analytics | Compare activity across releases |
| Recent Activity | Review recent click events |
| CSV Export | Download analytics data |

### Authentication & Authorization

The admin dashboard uses email/password authentication and database-backed role-based access control.

- Unauthenticated users are redirected to `/auth`.
- Authenticated non-admin users cannot access analytics.
- Admin permissions are verified server-side.
- The `public.has_role` security-definer function handles role verification.

### Giving an Account Admin Access

**Step 1 — Create an account**

Register through `/auth`, or add the account through **More → Users** in the Lovable editor.

**Step 2 — Assign the admin role**

Execute the following SQL using an authorized database/editor connection:

```sql
INSERT INTO public.user_roles (user_id, role)
SELECT id, 'admin'
FROM auth.users
WHERE email = '<owner-email>';
```

Replace `<owner-email>` with the actual account email.

**Important:** An account must have an entry in `user_roles` before it can access the analytics dashboard. Authorization is enforced server-side rather than relying on frontend visibility.

---

## 🗄️ Database Architecture

The backend database is provisioned through Lovable Cloud.

Database migrations are maintained in:

```text
drizzle/migrations/
```

### Database Tables

**1. `user_roles`**

Responsible for storing user permission assignments.

- Stores administrative roles separately from user profiles.
- Supports role-based access control.
- Used by server-side authorization.

**2. `download_clicks`**

Stores anonymous download-button interaction events.

- Records button placement.
- Stores release version and page information.
- Supports analytics and reporting.

### Database Access Policies

| Operation | Permission |
|---|---|
| INSERT | Public, subject to validation |
| SELECT | Admin users only |

Allowed button sources:

```text
navbar
hero
download
footer
```

Admin read access is protected through:

```sql
has_role(auth.uid(), 'admin')
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| TanStack Start | Full-stack React framework |
| React 19 | Component-based UI |
| TypeScript | Type safety |
| Tailwind CSS v4 | Styling and responsive design |
| Motion for React | Animations and transitions |
| Recharts | Analytics visualization |
| Lovable Cloud | Managed database and authentication |
| Drizzle | Database migrations |
| Vitest | Unit testing |
| GitHub Releases API | Dynamic installer information |

### Design System

**Digital Paper Atelier**

A custom design system defined in `src/styles.css`, focused on a polished document-inspired aesthetic, clean typography, modern layouts, and smooth interactions.

Motion effects are designed to respect reduced-motion preferences.

---

## 🏗️ Project Structure

```text
DocuForge-Website/
│
├── src/
│   ├── lib/
│   │   └── installer.ts
│   │
│   ├── styles.css
│   │
│   └── test/
│       └── installer.test.ts
│
├── drizzle/
│   └── migrations/
│
├── .env.example
├── package.json
└── README.md
```

*Additional application routes, components, and configuration files are maintained in their respective project directories.*

---

## ⚙️ Environment Configuration

The `.env.example` file documents the required environment variable placeholders.

Lovable Cloud automatically provisions the relevant environment configuration when deployed through Lovable.

For self-hosting:

1. Configure the required environment variables.
2. Connect your database and authentication provider.
3. Apply the database migrations.
4. Build and deploy the application.

**Security recommendations:**

- Never commit API keys or database credentials.
- Never expose private secrets through `VITE_*` variables.
- Keep administrative authorization on the server.
- Restrict analytics access through database policies.

---

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/rsyedmuhammad428-cmd/DocuForge-Website.git

# Navigate into the project
cd DocuForge-Website

# Install dependencies
npm install

# Start development server
npm run dev
```

### Testing

Run the unit tests:

```bash
npm run test
```

### Production Build

```bash
npm run build
```

---

## ☁️ Deployment

The primary deployment platform is **Lovable**, using its managed hosting and connected Cloud backend.

No manual Vercel configuration is required for the primary deployment workflow.

For self-hosting, build the application using `npm run build`, configure the required production environment variables, and deploy using a compatible TanStack Start hosting adapter.

---

## 🔒 Privacy & Security

Privacy and responsible data handling are important parts of the DocuForge ecosystem.

- Anonymous download-button event tracking.
- No IP address collection by the click analytics implementation.
- No personal tracking identifiers in click events.
- Server-side admin authorization.
- Database-level access restrictions.
- Offline-first desktop application philosophy.
- Secure handling of environment variables.

For more information, see the website's `/privacy` page.

---

## 👨‍💻 Developed By

**Syed Muhammad Raza Zaidi**

Full Stack Developer · AI/LLM Engineer · Agentic AI Systems

Building practical software products through modern web technologies, AI engineering, and open-source development.

🌐 **Portfolio:** https://raza-ai-portfolio.vercel.app/

💻 **GitHub:** https://github.com/rsyedmuhammad428-cmd

🔗 **LinkedIn:** https://www.linkedin.com/in/syed-muhammad-raza-zaidi-286957373/

---

## 📄 License

See the repository's `LICENSE` file for licensing and usage permissions.

---

<p align="center">
  <b>DocuForge — Powered by RazaZaidi.AI</b>
  <br/>
  Making document management simpler, smarter, and more private.
  <br/><br/>
  ⭐ If you find this project interesting, consider starring the repository!
</p>
