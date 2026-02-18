# 🚀 Complete Setup Guide

## ✅ What We Have
- Stripe keys configured ✓
- Landing page ready ✓
- Dashboard ready ✓
- Auto-delivery system ready ✓

## 📋 Steps to Go Live

### Step 1: Get Gmail App Password (5 minutes)

**Go to:** https://myaccount.google.com/apppasswords

**You must have 2-Factor Auth enabled first.**

1. Click "Select app" → "Other"
2. Name it: "Lead Portal"
3. Click "Generate"
4. **Copy the 16-character password**
5. **Send it to me** (I'll add to .env)

---

### Step 2: Create GitHub Repo (2 minutes)

1. Go to https://github.com/new
2. Repository name: `seacoast-lead-portal`
3. Make it **Public**
4. Don't initialize with README
5. Click "Create repository"

**Give me the repo URL** (looks like: `https://github.com/YOUR_USERNAME/seacoast-lead-portal`)

---

### Step 3: Push Code to GitHub (I'll do this)

Once you give me:
- Gmail app password
- GitHub repo URL

I'll:
1. Add the password to .env
2. Push all code to GitHub
3. Connect to Netlify
4. Give you the live site URL

---

### Step 4: Connect Netlify (2 minutes)

1. Go to https://app.netlify.com/start
2. Click "GitHub"
3. Authorize Netlify
4. Select your `seacoast-lead-portal` repo
5. Click "Deploy site"

**Site will be live in 2 minutes!**

---

## 📊 After Deployment

You'll have:
- **Live landing page:** `https://your-site.netlify.app`
- **Dashboard:** `https://your-site.netlify.app/dashboard`
- **Auto-emails:** Working with Gmail
- **Stripe payments:** Live and ready

**You can immediately:**
1. Send signup link to interested vendors
2. They pay → Get subscribed instantly
3. New permits → Auto-emailed to them
4. You collect $200-375/month per vendor

---

## 🎯 What I Need From You

1. **Gmail App Password** (16 characters from Google)
2. **GitHub Repo URL** (after you create it)

Then I push everything and give you the live site URL!

---

## 📱 Testing After Launch

1. Visit your landing page
2. Sign up as test vendor (use Stripe test card: `4242 4242 4242 4242`)
3. Run `python3 permit_lead_generator.py`
4. Check that test vendor received email
5. Check dashboard shows the lead

**Ready to get these 2 pieces of info from you!**
