# ⚡ QUICK START GUIDE - Get Live in 30 Minutes

## What You're Getting
A complete AI cover letter generator that makes money on autopilot. Users pay $9.99 for 5 cover letters. You keep ~$8.65 profit per customer.

---

## 🎯 3-Step Setup

### STEP 1: Get API Keys (10 minutes)

**A) Anthropic API Key**
1. Go to: https://console.anthropic.com
2. Sign up → Click "Get API Keys" → Create Key
3. Copy the key (starts with `sk-ant-`)
4. Add $10 to your account (Settings → Billing)

**B) Stripe Keys** 
1. Go to: https://dashboard.stripe.com/register
2. Sign up → Complete business profile
3. Click "Developers" → "API Keys"
4. Copy both:
   - Publishable key (`pk_test_...`)
   - Secret key (`sk_test_...`)

---

### STEP 2: Deploy (15 minutes)

**A) Create GitHub Account (if you don't have one)**
- Go to: https://github.com/join

**B) Upload Files**
1. Go to: https://github.com/new
2. Name: `cover-letter-ai`
3. Create repository
4. Click "uploading an existing file"
5. Drag ALL files from this folder
6. Commit

**C) Deploy to Vercel**
1. Go to: https://vercel.com/signup
2. Sign up with GitHub
3. Click "Add New Project"
4. Select `cover-letter-ai` repo
5. Click "Deploy" (wait 2 min)

**D) Add Environment Variables**
In Vercel:
1. Go to your project → "Settings" → "Environment Variables"
2. Add three variables:

```
Name: STRIPE_SECRET_KEY
Value: sk_test_your_secret_key_here

Name: ANTHROPIC_API_KEY  
Value: sk-ant-your_key_here

Name: DOMAIN
Value: https://your-project.vercel.app
```

3. Click "Redeploy" (top right)

---

### STEP 3: Update Frontend (5 minutes)

1. In GitHub, click your `cover-letter-ai` repo
2. Click `index.html`
3. Click the pencil icon (Edit)
4. Find line 293 (use Ctrl+F to search):
```javascript
const stripe = Stripe('pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY');
```
5. Replace with YOUR publishable key:
```javascript
const stripe = Stripe('pk_test_your_actual_key');
```
6. Click "Commit changes"
7. Vercel auto-deploys (wait 1 min)

---

## ✅ Test It

1. Visit your Vercel URL: `https://your-project.vercel.app`
2. Click "Get Started"
3. Use test card: `4242 4242 4242 4242`
4. Expiry: 12/25, CVC: 123
5. Should redirect to app with 5 credits
6. Paste job description + resume
7. Generate cover letter!

**It works?** You're live! 🎉

---

## 💰 Go Live (Accept Real Money)

1. In Stripe, toggle "Test mode" to OFF (top right)
2. Copy LIVE keys (`pk_live_...` and `sk_live_...`)
3. Update:
   - Vercel env variables (STRIPE_SECRET_KEY)
   - GitHub index.html (publishable key)
4. Connect bank account in Stripe for payouts

**Done!** You can now accept real payments.

---

## 📣 Get Your First Customer Today

**Post on Reddit NOW:**
1. Go to: r/resumes or r/jobs
2. Post: "I made a tool that generates cover letters in 30 seconds - would love feedback"
3. Link to your site
4. Be helpful in comments

**Share on Social Media:**
- LinkedIn: "Just launched my first SaaS product!"
- Twitter: Share the link with #jobsearch
- Facebook: Post in job search groups

**Goal:** 3-5 customers in first week = $30-50

---

## 🆘 Common Issues

**"Stripe error"**
→ Check you copied the right keys (test vs live)

**"Failed to generate"**
→ Check Anthropic API key, make sure you added credits

**"No credits showing"**
→ Clear browser cache or try incognito mode

**Still stuck?**
→ Check Vercel logs: Project → Deployments → Click latest → "Functions" tab

---

## 📊 Track Your Money

**Stripe Dashboard:** See all payments in real-time
- Daily revenue
- Number of customers
- Automatic payouts to bank (every 2 days)

**Vercel Dashboard:** See traffic
- How many visitors
- What pages they visit
- Conversion rate

---

## 🚀 Next Steps

**First $100:**
- Post on Reddit 2x/day
- Share on social media daily
- Join job search Facebook groups

**First $500:**
- Start tracking which marketing works
- Double down on best channels
- Consider small paid ads ($5/day)

**First $1,000:**
- Celebrate! 🎉
- Add more features
- Increase marketing budget

---

## 💡 Pro Tips

1. **Price testing:** Try $7.99 or $12.99 to see what converts better
2. **Add urgency:** "Limited launch price" or "Only $9.99 this week"
3. **Social proof:** Screenshot testimonials and add to landing page
4. **Email list:** Add a "Join waitlist" for future features
5. **Upsell:** After they use 5 credits, offer 10 more for $17.99

---

## File Structure (What You're Deploying)

```
cover-letter-ai/
├── index.html              (Your website + app interface)
├── api/
│   ├── create-checkout.js  (Stripe payment processing)
│   └── generate-letter.js  (AI cover letter generation)
├── package.json            (Dependencies)
├── vercel.json            (Deployment config)
└── README.md              (Full documentation)
```

---

## 🎉 You Did It!

You now have a real business that:
- ✅ Accepts payments automatically
- ✅ Generates AI cover letters
- ✅ Runs 24/7 with zero maintenance
- ✅ Can make $1,000+/month

**Go get your first customer! 🚀**
