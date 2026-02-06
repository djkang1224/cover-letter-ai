# ✅ Deployment Checklist

Use this checklist to ensure everything is set up correctly before going live.

---

## 📋 Pre-Deployment (Do This First)

### 1. Get API Keys
- [ ] Created Anthropic account at console.anthropic.com
- [ ] Generated Anthropic API key (starts with sk-ant-)
- [ ] Added at least $10 credit to Anthropic account
- [ ] Created Stripe account at stripe.com
- [ ] Completed Stripe business profile
- [ ] Got Stripe Secret Key (sk_test_... or sk_live_...)
- [ ] Got Stripe Publishable Key (pk_test_... or pk_live_...)

### 2. Create Accounts
- [ ] GitHub account created (if deploying via GitHub)
- [ ] Vercel account created at vercel.com

---

## 🚀 Deployment Steps

### 3. Upload to GitHub
- [ ] Created new repository named "cover-letter-ai"
- [ ] Uploaded all files from this folder
- [ ] Verified all files are visible in GitHub

### 4. Deploy to Vercel
- [ ] Connected GitHub to Vercel
- [ ] Imported cover-letter-ai repository
- [ ] Clicked "Deploy"
- [ ] Deployment succeeded (got a .vercel.app URL)

### 5. Configure Environment Variables
In Vercel → Project → Settings → Environment Variables:
- [ ] Added STRIPE_SECRET_KEY
- [ ] Added ANTHROPIC_API_KEY  
- [ ] Added DOMAIN (your .vercel.app URL)
- [ ] Clicked "Redeploy"

### 6. Update Frontend Code
- [ ] Edited index.html on GitHub
- [ ] Found line 293: `const stripe = Stripe('pk_test_REPLACE...')`
- [ ] Replaced with YOUR Stripe publishable key
- [ ] Committed changes
- [ ] Verified Vercel auto-deployed

---

## 🧪 Testing Phase

### 7. Test Payment Flow
- [ ] Visited your .vercel.app URL
- [ ] Clicked "Get Started"
- [ ] Used test card: 4242 4242 4242 4242
- [ ] Successfully redirected to app interface
- [ ] Sees "5 credits" displayed

### 8. Test Cover Letter Generation
- [ ] Pasted a job description (at least 50 words)
- [ ] Pasted a resume (at least 100 words)
- [ ] Clicked "Generate Cover Letter"
- [ ] Cover letter appeared within 10 seconds
- [ ] Credits decreased from 5 to 4
- [ ] Successfully copied cover letter to clipboard

### 9. Test Credit Persistence
- [ ] Refreshed the page
- [ ] Credits still show correct number
- [ ] Can generate another letter
- [ ] Credits decrease again

### 10. Test Error Handling
- [ ] Tried generating without job description → Got error
- [ ] Tried generating without resume → Got error
- [ ] After using all 5 credits → Cannot generate more

---

## 💰 Going Live (Production)

### 11. Switch to Live Mode
- [ ] In Stripe, toggled from "Test mode" to "Live mode"
- [ ] Copied LIVE secret key (sk_live_...)
- [ ] Copied LIVE publishable key (pk_live_...)
- [ ] Updated STRIPE_SECRET_KEY in Vercel (live key)
- [ ] Updated publishable key in index.html (live key)
- [ ] Redeployed
- [ ] Verified live keys work

### 12. Connect Bank Account
- [ ] In Stripe, went to Settings → Bank accounts
- [ ] Added bank account for payouts
- [ ] Verified bank account
- [ ] Set payout schedule (automatic every 2 days)

### 13. Final Production Test
- [ ] Used REAL card with small amount ($9.99)
- [ ] Payment went through successfully
- [ ] Generated a cover letter with real credits
- [ ] Checked Stripe dashboard - payment appears
- [ ] Checked bank account will receive payout

---

## 📣 Marketing Setup

### 14. Prepare Marketing Materials
- [ ] Screenshot of the tool working
- [ ] Wrote 3-5 social media posts
- [ ] Created Reddit account (if don't have)
- [ ] Joined r/resumes, r/jobs, r/careerguidance
- [ ] Prepared LinkedIn post

### 15. Launch Day
- [ ] Posted on Reddit (2 different subreddits)
- [ ] Posted on LinkedIn
- [ ] Posted on Twitter/X
- [ ] Shared with friends/family
- [ ] Added to relevant Facebook groups

---

## 📊 Monitoring

### 16. Set Up Tracking
- [ ] Bookmarked Stripe dashboard
- [ ] Bookmarked Vercel analytics
- [ ] Created simple spreadsheet for tracking
- [ ] Set up email notifications in Stripe

### 17. Week 1 Checks
- [ ] Checked Stripe daily for sales
- [ ] Monitored Vercel for errors
- [ ] Responded to any support emails
- [ ] Tracked which marketing channels work

---

## 🔧 Optional But Recommended

### 18. Domain Setup (Optional)
- [ ] Bought custom domain (e.g., coverletter-ai.com)
- [ ] Connected domain to Vercel
- [ ] Updated DOMAIN env variable
- [ ] Updated Stripe success/cancel URLs

### 19. Analytics (Optional)
- [ ] Added Google Analytics
- [ ] Set up conversion tracking
- [ ] Created goals in Google Analytics

### 20. Email Setup (Optional)
- [ ] Created support@yourdomain.com email
- [ ] Set up auto-responder
- [ ] Added email to website footer

---

## 🚨 Troubleshooting

If something doesn't work, check:

**Payment Issues:**
- [ ] Stripe keys match (test vs live)
- [ ] Stripe account is activated
- [ ] Bank account connected
- [ ] No typos in environment variables

**Generation Issues:**
- [ ] Anthropic API key is correct
- [ ] Anthropic account has credits
- [ ] Check Vercel function logs for errors
- [ ] Job description and resume are long enough

**Frontend Issues:**
- [ ] Publishable key updated in index.html
- [ ] Latest deployment is live
- [ ] Clear browser cache
- [ ] Try incognito mode

---

## 📈 Success Metrics

### First Week Goals
- [ ] At least 1 paying customer
- [ ] No technical errors
- [ ] Positive feedback from users

### First Month Goals
- [ ] 20-30 customers ($200-300 revenue)
- [ ] Identified best marketing channel
- [ ] Created content marketing pipeline

### Three Month Goal
- [ ] 100+ customers ($1,000/month revenue)
- [ ] Automated marketing
- [ ] Consistent daily sales

---

## 🎉 Congratulations!

Once you've checked all boxes above, you have a fully functional, money-making business!

**Next Steps:**
1. Keep marketing consistently
2. Respond to customer feedback
3. Track what works
4. Scale successful channels
5. Consider adding features

**Remember:** The business is built. Now you just need to drive traffic to it. The product works - focus on marketing!

---

## 📞 Need Help?

If stuck, check:
1. README.md - Full documentation
2. QUICK_START.md - Condensed guide
3. MARKETING.md - Marketing strategies
4. Vercel logs - Technical errors
5. Stripe dashboard - Payment issues

**You got this!** 🚀
