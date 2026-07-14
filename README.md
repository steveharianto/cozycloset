# 🧸 CozyCloset

**CozyCloset** is a simple, cozy wardrobe tracker I built for personal use. It helps me keep track of which clothes are available, currently being worn, in the wash, missing, or archived.

The application is designed to be lightweight, mobile-friendly, and easy to use without requiring a large frontend framework.

> This is a personal project created around my own wardrobe-tracking workflow. It is shared publicly as a learning project and may require additional setup or modification before being used by others.

---

## ✨ Features

- Passwordless email sign-in using a magic link
- Personal wardrobe collection
- Three photos for each clothing item
- Clothing search
- Status filters
- Clothing status tracking:
  - Available
  - Wearing
  - In wash
  - Missing
  - Archived
- Multi-select mode for marking clothes as being worn
- Wear-count tracking
- Last-worn information
- Missing-item duration
- Automatic status processing through Supabase functions
- Clothing status history
- Responsive design for phones, tablets, and desktop browsers
- Persistent authentication sessions
- Accessible keyboard focus states
- Reduced-motion support

---

## 🖼️ How It Works

### Add clothing

Each clothing item can be saved with:

1. Three photos
2. A recognizable name
3. An initial `Available` status

The photos make items easier to identify later, especially when multiple pieces have similar names.

### Track clothing status

Each item can move through several statuses:

- **Available** — Stored and ready to wear
- **Wearing** — Currently being worn
- **In wash** — Being washed or waiting to return to the wardrobe
- **Missing** — Cannot currently be located
- **Archived** — No longer part of the active wardrobe

### Select clothes to wear

Selection mode allows multiple clothing items to be selected and marked as `Wearing` together.

### View item history

Each item includes a status history showing when it moved between wardrobe states.

---

## 🛠️ Technology

CozyCloset uses:

- HTML5
- CSS3
- Vanilla JavaScript
- Supabase Authentication
- Supabase PostgreSQL
- Supabase Storage
- Supabase RPC functions
- Google Fonts

The project intentionally avoids a large frontend framework so it can remain lightweight and easy to deploy as a static site.

---

## 📁 Project Structure

```text
cozycloset/
├── index.html
├── README.md
├── LICENSE
└── .gitignore
```

The application is currently contained in a single `index.html` file, including its structure, styling, and client-side logic.

---

## 🚀 Running Locally

### Option 1: Use a local web server

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/cozycloset.git
cd cozycloset
```

Start a local server with Python:

```bash
python3 -m http.server 8080
```

Open the application at:

```text
http://localhost:8080
```

### Option 2: Use Visual Studio Code

If you use Visual Studio Code, you can open the repository and serve `index.html` using a local development-server extension.

Opening the file directly with a `file://` URL is not recommended because authentication redirects and browser security behavior may differ from a hosted environment.

---

## ☁️ Supabase Setup

This application requires a Supabase project.

Before running your own copy, configure the following values in `index.html`:

```js
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";
const BUCKET = "clothes-images";
```

Do not include a Supabase service-role key in client-side code.

### Required database tables

The frontend expects the following tables:

```text
clothes
clothes_images
clothes_status_logs
```

### Required Storage bucket

Create a Supabase Storage bucket named:

```text
clothes-images
```

The application currently obtains public image URLs. If the bucket is private, the image-loading implementation must be changed to use signed URLs.

### Required database functions

The frontend expects these Supabase RPC functions:

```text
advance_due_statuses
mark_clothes_wearing
mark_clothes_missing
mark_clothes_found
archive_clothes
```

The exact SQL schema and function definitions are specific to this personal project and are not currently included in the repository.

---

## 🔐 Security Notes

This is a client-side application, so database security must be enforced in Supabase rather than relying on frontend filters.

Row Level Security should be enabled for:

```text
clothes
clothes_images
clothes_status_logs
storage.objects
```

Policies should ensure that authenticated users can access only records and files belonging to their own user ID.

For example, user-owned records should be restricted according to the authenticated Supabase user:

```sql
user_id = auth.uid()
```

The frontend's `user_id` query filters are for application behavior and should not be treated as the primary security boundary.

---

## 🌐 Deployment

Because CozyCloset is a static frontend, it can be hosted using services such as:

- GitHub Pages
- Cloudflare Pages
- Netlify
- Vercel
- Any static web server

### GitHub Pages

1. Upload the project to a GitHub repository.
2. Open the repository's **Settings**.
3. Select **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the appropriate branch and the repository root.
6. Save the configuration.
7. Add the resulting site URL to the allowed redirect URLs in Supabase Authentication.

Magic-link authentication requires the deployed URL to be permitted by the Supabase authentication redirect configuration.

---

## ⚙️ Authentication

CozyCloset uses passwordless email authentication.

The basic flow is:

1. The user enters an email address.
2. Supabase sends a magic sign-in link.
3. The link redirects back to CozyCloset.
4. Supabase detects and stores the authenticated session.
5. The wardrobe is loaded for that user.

When deploying the application, make sure the production site URL is configured in the Supabase authentication settings.

---

## 🎨 Design

The interface uses a warm and minimal visual style with:

- Cream backgrounds
- Brown typography
- Peach primary actions
- Pastel status indicators
- Rounded cards and controls
- Mobile-first layouts
- Clear selection states
- Responsive clothing grids

The design is intended to make routine wardrobe updates feel straightforward rather than administrative.

---

## ⚠️ Personal-Use Disclaimer

CozyCloset was developed primarily for my own personal use and learning.

It is not currently intended to be:

- A commercial wardrobe-management platform
- A production-ready multi-tenant service
- A replacement for an inventory-management system
- A guaranteed backup or archival solution

The repository is provided as-is. Anyone adapting it for their own use should review the database schema, Row Level Security policies, Storage permissions, authentication configuration, and error handling before deployment.

---

## 🗺️ Possible Future Improvements

Ideas I may explore in the future include:

- Clothing categories
- Color and brand fields
- Outfit combinations
- Seasonal wardrobe filters
- Favorites
- Clothing notes
- Image compression before upload
- Private Storage with signed image URLs
- Improved upload progress and retry handling
- Offline support
- Installable Progressive Web App support
- Wardrobe statistics
- Export and backup tools
- Automated image cleanup when deleting an item

These are possibilities rather than commitments.

---

## 🤝 Contributions

This repository represents a personal project and is not actively maintained as a community product.

Suggestions and issue reports are welcome, but proposed changes may not align with my personal workflow or project direction.

If you want to significantly customize CozyCloset, forking the repository may be the easiest approach.

---

## 📄 License

This project is available for personal and educational use.

Before publishing the repository, add a license that matches how you want others to use the project. For an open-source release, the MIT License is a common permissive option.

If no license is included, standard copyright restrictions generally apply.

---

## 👤 Author

Created as a personal wardrobe-tracking project by **Steven Harianto**.