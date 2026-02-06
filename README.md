# CoverLetterAI - Complete Setup Guide

## 🎯 What This Is

A fully automated SaaS business that generates AI-powered cover letters for job seekers. Users pay $9.99 once to get 5 cover letter credits. The entire system runs automatically - no manual work required after setup.

**Expected Revenue:** $1,000/month with ~100 customers

---

## 📋 Prerequisites

You'll need accounts for:
1. **Vercel** (free hosting) - https://vercel.com
2. **Stripe** (payment processing) - https://stripe.com
3. **Anthropic** (AI API) - https://console.anthropic.com
4. **GitHub** (optional, for deployment) - https://github.com

---

## 🚀 Setup Instructions (Step-by-Step)

### Step 1: Get Your API Keys

#### Anthropic API Key
1. Go to https://console.anthropic.com
2. Sign up or log in
3. Click "API Keys" in the left sidebar
4. Click "Create Key"
5. Copy the key (starts with `sk-ant-`)
6. **Cost:** ~$0.15 per cover letter generated (you'll spend ~$15 for 100 customers, making ~$985 profit)

#### Stripe API Keys
1. Go to https://dashboard.stripe.com
2. Sign up or log in
3. Complete your business profile (required to accept payments)
4. Click "Developers" → "API Keys"
5. Copy both:
   - **Publishable key** (starts with `pk_test_` for testing or `pk_live_` for production)
   - **Secret key** (starts with `sk_test_` for testing or `sk_live_` for production)
6. **Important:** Start with TEST keys, switch to LIVE keys when ready to accept real payments
7. **Fees:** Stripe charges 2.9% + $0.30 per transaction (you keep ~$9.40 per sale)

---

### Step 2: Deploy to Vercel

#### Option A: Deploy via Vercel Dashboard (Easiest)

1. **Create GitHub Repository**
   - Go to https://github.com/new
   - Name it `cover-letter-ai`
   - Create repository
   - Upload all files from this folder to the repository

2. **Deploy to Vercel**
   - Go to https://vercel.com
   - Click "Add New" → "Project"
   - Import your GitHub repository
   - Vercel will auto-detect the setup

3. **Add Environment Variables**
   - In Vercel project settings → "Environment Variables"
   - Add these three variables:
     ```
     STRIPE_SECRET_KEY = sk_test_your_key_here
     ANTHROPIC_API_KEY = sk-ant-your_key_here
     DOMAIN = https://your-project.vercel.app
     ```
   - Click "Save"

4. **Deploy**
   - Click "Deploy"
   - Wait 2-3 minutes
   - Your site will be live at `https://your-project.vercel.app`

#### Option B: Deploy via CLI (Advanced)

```bash
# Install Vercel CLI
npm install -g vercel

# Login to Vercel
vercel login

# Deploy
vercel

# Add environment variables
vercel env add STRIPE_SECRET_KEY
vercel env add ANTHROPIC_API_KEY
vercel env add DOMAIN

# Deploy to production
vercel --prod
```

---

### Step 3: Update Stripe Publishable Key

1. Open the deployed website
2. Open browser developer tools (F12)
3. Go to Sources → index.html
4. Find this line (around line 293):
   ```javascript
   const stripe = Stripe('pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY');
   ```
5. In your Vercel dashboard:
   - Go to your project
   - Click "Deployments" → Latest deployment → Click the 3 dots → "Edit source code"
   - Or redeploy via GitHub after making the change
6. Replace `pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY` with your actual Stripe publishable key
7. Redeploy

**OR** (Easier): Edit `index.html` in your GitHub repo, commit, and Vercel auto-deploys.

---

### Step 4: Test Everything

1. **Test Payment Flow**
   - Visit your website
   - Click "Get Started"
   - Use Stripe test card: `4242 4242 4242 4242`
   - Expiry: Any future date
   - CVC: Any 3 digits
   - You should be redirected to the app with 5 credits

2. **Test Cover Letter Generation**
   - Paste a job description
   - Paste a resume
   - Click "Generate Cover Letter"
   - Should take ~5-10 seconds
   - Cover letter appears on the right

3. **Check Credits Deduction**
   - Credits should decrease from 5 to 4
   - Refresh page - credits should persist

---

### Step 5: Go Live

1. **Switch to Live Stripe Keys**
   - In Stripe dashboard, switch from "Test mode" to "Live mode" (toggle in top right)
   - Copy your LIVE keys (`pk_live_...` and `sk_live_...`)
   - Update both:
     - `STRIPE_SECRET_KEY` in Vercel environment variables
     - Publishable key in `index.html`
   - Redeploy

2. **Verify Stripe Setup**
   - Make sure your Stripe account is fully activated
   - Bank account connected for payouts
   - Business details completed

---

## 💰 Pricing & Economics

**Price:** $9.99 per 5 credits

**Costs per customer:**
- Stripe fee: $0.59 (2.9% + $0.30)
- AI cost: ~$0.75 (5 cover letters × $0.15 each)
- **Total cost:** ~$1.34
- **Net profit:** ~$8.65 per customer

**To reach $1,000/month:**
- Need ~100 customers per month
- That's ~3-4 customers per day
- Or ~25 customers per week

---

## 📣 Marketing Ideas (How to Get Customers)

### Free Marketing Channels

1. **Reddit**
   - Post in: r/resumes, r/jobs, r/careerguidance, r/GetEmployed
   - Be helpful first, mention your tool naturally
   - Example post: "I built a free tool that helped me generate cover letters in 30 seconds"

2. **Twitter/X**
   - Tweet about your tool
   - Use hashtags: #jobsearch #careeradvice #jobhunting
   - Share success stories

3. **LinkedIn**
   - Post about your journey building this
   - Join job search groups
   - Help people and mention your tool

4. **Facebook Groups**
   - Join job search / career advice groups
   - Answer questions and share your tool

5. **TikTok/Instagram**
   - Short videos showing how it works
   - "Day in the life of a job seeker" content

### Paid Marketing (If you want to scale faster)

1. **Google Ads**
   - Target keywords: "cover letter generator", "job application help"
   - Budget: Start with $5-10/day

2. **Facebook/Instagram Ads**
   - Target: 22-35 year olds, recently graduated
   - Budget: Start with $5/day

---

## 🔧 Maintenance

**Good news:** This requires almost ZERO maintenance!

**Monthly tasks:**
1. Check Stripe dashboard for revenue
2. Monitor Anthropic API usage (should be minimal cost)
3. Respond to support emails (if any)

**That's it!** The system runs itself.

---

## 📧 Support Setup

Create a simple email: `support@coverletter-ai.com` (or use Gmail)

**Set up auto-responder:**
"Thanks for contacting CoverLetterAI! We typically respond within 24 hours. For immediate help, check our FAQ at [your-website]."

Most questions will be:
- How to use credits → FAQ answers this
- Payment issues → Stripe handles automatically
- Technical problems → Usually solved by refreshing browser

---

## 📊 Tracking Success

**Key Metrics to Watch:**

1. **Stripe Dashboard**
   - Total revenue
   - Number of customers
   - Conversion rate

2. **Vercel Analytics** (free)
   - Page views
   - Where visitors come from
   - Conversion funnel

3. **Simple Spreadsheet**
   - Track marketing channels
   - Which posts/ads drove sales
   - Cost per customer

---

## 🚨 Troubleshooting

### "Payment failed"
- Check Stripe keys are correct (live vs test)
- Verify Stripe account is activated
- Check webhook settings in Stripe

### "Failed to generate cover letter"
- Check Anthropic API key is valid
- Check you have credits in Anthropic account
- Look at Vercel logs for error details

### "Credits not showing"
- Clear browser localStorage
- Make sure Stripe redirect URL is correct
- Check browser console for errors

---

## 🎓 Next Steps After Launch

### Week 1-2: Get First Customers
- Post on Reddit daily
- Share on social media
- Ask friends/family to try and share

### Week 3-4: Optimize
- Track which marketing channels work
- Double down on what works
- Adjust pricing if needed (test $7.99 or $12.99)

### Month 2-3: Scale
- Once you have steady customers, consider paid ads
- Build email list for repeat purchases
- Add "buy more credits" option prominently

---

## 💡 Advanced Features to Add Later

Once you hit $1,000/month, you can add:
1. **Subscription model** ($19.99/month for unlimited)
2. **Resume review feature** (upsell at $14.99)
3. **LinkedIn profile optimization** (another product)
4. **Bulk discounts** (10 credits for $17.99)
5. **Referral program** (give 1 free credit per referral)

---

## ❓ FAQ

**Q: Do I need to know how to code?**
A: No! Just follow the setup steps. Copy-paste the API keys where indicated.

**Q: How long does setup take?**
A: 30-60 minutes if you follow this guide step by step.

**Q: What if something breaks?**
A: Contact me or check Vercel logs. Most issues are API key problems.

**Q: Can I customize the design?**
A: Yes! The `index.html` file is fully customizable. Use AI to help you modify it.

**Q: How do I get paid?**
A: Stripe automatically deposits money to your bank account every 2 days.

**Q: What if I want to stop the business?**
A: Just delete the Vercel project. No ongoing costs.

---

## 📞 Support

If you need help during setup, you can:
1. Check Vercel documentation: https://vercel.com/docs
2. Check Stripe documentation: https://stripe.com/docs
3. Check Anthropic documentation: https://docs.anthropic.com

---

## 🎉 You're Ready!

Follow the steps above, and you'll have a live, revenue-generating business in under an hour. Good luck! 🚀
