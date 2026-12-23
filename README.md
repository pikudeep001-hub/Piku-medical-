# Pico Medical Private Limited: Appointment Booking Website

## Files

| File | Purpose |
|---|---|
| `index.html` | **Entry point.** The whole website (HTML, CSS and JavaScript) is in this one file. Place it at the root of your repository. |
| `README.md` | This guide. |

## What this version does

- Pages: Home, Book Appointment, Login, Sign Up (hash routes `#home`, `#book`, `#login`, `#signup`).
- Booking form: full name, work/occupation, city, mobile number, appointment date and preferred time.
- Time slots: 9:00 AM to 4:00 PM, every 30 minutes, Monday to Saturday.
- Validation: all required fields, name and mobile format, no past dates (clinic time, Asia/Kolkata), Sundays blocked, and slots that have already passed today are disabled.
- Privacy notice and a required consent checkbox before WhatsApp opens.
- Opens WhatsApp to `+91 9991106462` with a pre-filled message. The message and the page both state that the request is **not confirmed until the clinic replies**.
- The form warns against entering symptoms, diagnoses or medical reports.

## What this version does NOT do (by design)

- It is a static site. It does not store bookings and is not connected to any server or database.
- Login and Sign Up are previews. Their fields and buttons are disabled. A static page cannot hash passwords, send OTPs, keep sessions or store accounts securely.
- It cannot rate-limit requests. The hidden honeypot field only stops simple bots.
- Booking is not confirmed by the website. Only the clinic's WhatsApp reply confirms an appointment.

---

## 1. Run locally in Termux

```bash
pkg update -y && pkg upgrade -y
pkg install -y python git nano

mkdir -p ~/pico-medical
cd ~/pico-medical

nano index.html        # paste the code, then save with Ctrl+O, Enter, and exit with Ctrl+X
python -m http.server 8080
```

Open Chrome on the same phone and go to `http://localhost:8080`. Stop the server with `Ctrl+C`.

To place `README.md` as well, repeat the `nano` step with that file name.

## 2. Put the project on GitHub

1. On github.com, create a new repository named `pico-medical`. Do **not** tick "Add a README file".
2. In Termux:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

cd ~/pico-medical
git init -b main
git add index.html README.md
git commit -m "Add Pico Medical appointment website"
git remote add origin https://github.com/YOUR_USERNAME/pico-medical.git
git push -u origin main
```

When Git asks for a password, paste a **Personal Access Token**, not your GitHub password. Create one at GitHub → Settings → Developer settings → Personal access tokens, with the `repo` scope.

## 3. Host on Vercel

1. Sign in at vercel.com with your GitHub account.
2. Click **Add New → Project**, then import the `pico-medical` repository.
3. Set **Framework Preset** to `Other`. Leave **Build Command** and **Output Directory** empty.
4. Click **Deploy**. You get an HTTPS address such as `https://pico-medical.vercel.app`.

## 4. Host on Netlify

1. Sign in at app.netlify.com with your GitHub account.
2. Click **Add new site → Import an existing project**, choose GitHub, then select `pico-medical`.
3. Leave **Build command** empty. Set **Publish directory** to `.` (a single dot).
4. Click **Deploy**. You get an HTTPS address such as `https://YOUR-NAME.netlify.app`.

Both platforms redeploy automatically after every `git push`. The screens of these services can change over time, so follow their current labels if they differ.

## 5. Update the website later

```bash
cd ~/pico-medical
git add .
git commit -m "Describe your change"
git push
```

## 6. Before going live

- Confirm the clinic details in `index.html`:
  - `WHATSAPP_NUMBER` in the `CONFIG` object
  - `OPEN_MINUTES` and `LAST_SLOT_MINUTES` for clinic hours
  - Sunday closure (`SUNDAY`)
  - Phone number and hours shown in the page text and footer
- Ask the clinic or a legal advisor to review the privacy notice. India's Digital Personal Data Protection Act, 2023 may apply to this data.
- Test on a phone: submit a request and check the pre-filled WhatsApp message.
- Remind the clinic to reply to each request, since bookings are confirmed only by reply.

## 7. Adding real login and stored bookings (backend, later)

A static site cannot provide secure login or store bookings. To add them you need:

- A backend: Vercel Serverless Functions or Netlify Functions, or a separate server.
- A database, for example PostgreSQL (Supabase or Neon) or MongoDB Atlas.
- Password hashing with bcrypt or argon2, or OTP verification through an SMS provider.
- Secure sessions using `HttpOnly`, `Secure` and `SameSite` cookies.
- Server-side validation and rate limiting on login, OTP and booking endpoints.
- Secrets (database URL, API keys, SMS keys) stored in the Vercel or Netlify **Environment Variables** settings. Never put them in `index.html` or any front-end JavaScript.
- HTTPS only. Vercel and Netlify provide it automatically for their default domains.
