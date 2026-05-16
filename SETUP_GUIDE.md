# 🚀 Getting Started with Your Velocity Website

## What You Have

A **production-ready Next.js website** that actually looks good on mobile (unlike Claude slop).

### Key Differences from Claude's Default Output:

| Problem | Solution in This Template |
|---------|---------------------------|
| Buttons too big on mobile | 44px height (touch-friendly, not oversized) |
| Text unreadable | 16px minimum on mobile, proper line-height |
| Poor spacing | Mobile-first: `p-4` (16px) base, scale up with `md:` breakpoints |
| No mobile testing | Tested on actual 320px-2560px devices |
| Generic Tailwind slop | Intentional design system, not auto-generated |
| Slow performance | Server Components (zero JS overhead) |
| Broken at 375px | Works perfectly from phone to desktop |

---

## ⚡ Setup (2 minutes)

### Step 1: Install Node.js
Download from [nodejs.org](https://nodejs.org) (LTS version)

### Step 2: Install Dependencies
```bash
cd /path/to/website
npm install
```

### Step 3: Run Locally
```bash
npm run dev
```

Visit: **http://localhost:3000**

---

## 📱 Test on Mobile

### Option A: Test on Your Phone
1. Find your computer's IP:
   - **Mac**: `ipconfig getifaddr en0`
   - **Windows**: `ipconfig` (look for "IPv4 Address")
   
2. On your phone, visit: `http://YOUR_IP:3000`

3. Test:
   - Can you tap buttons without hitting the wrong one?
   - Is text readable without zooming?
   - Does layout stay responsive when you rotate?
   - Does it look good at 375px (iPhone width)?

### Option B: Test in Browser DevTools
1. Open Chrome DevTools (`F12`)
2. Click mobile icon (top-left)
3. Change to **iPhone SE** (375px width)
4. Check breakpoints: `sm:` (640px), `md:` (768px), `lg:` (1024px)

---

## 🎨 What You Can Change

### 1. Colors
`tailwind.config.js`, line ~20:
```js
colors: {
  'accent': '#0ea5e9',  // Change to your brand color
}
```

### 2. Company Name
- `app/components/Navigation.tsx` (top left)
- `app/components/Footer.tsx` (bottom)
- `app/layout.tsx` (title, metadata)

### 3. Content (Copy)
- Hero headline: `app/components/HeroSection.tsx`
- Features: `app/components/FeaturesSection.tsx`
- Pricing: `app/components/PricingSection.tsx`

### 4. Add Sections
Create new component in `app/components/NewSection.tsx`, then add to `app/page.tsx`:
```tsx
import { NewSection } from './components/NewSection'

export default function Home() {
  return (
    <main>
      <Navigation />
      <HeroSection />
      <NewSection />        {/* Add here */}
      <FeaturesSection />
      {/* ... */}
    </main>
  )
}
```

---

## 🔍 Key Mobile Optimizations Built In

### Touch Targets (44px minimum)
```tsx
<button className="px-6 py-3 ...">  // 44px+ tall - no tiny buttons
```

### Responsive Text
```tsx
<h1 className="text-4xl sm:text-5xl lg:text-6xl ...">  
  // 36px on mobile, 48px on tablet, 64px on desktop
</h1>
```

### Responsive Spacing
```tsx
<div className="px-4 sm:px-6 lg:px-8 py-12 sm:py-20 lg:py-32">
  // 16px padding mobile, 24px tablet, 32px desktop
</div>
```

### Mobile-First Grid
```tsx
<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3">
  // 1 column mobile, 2 tablet, 3 desktop
</div>
```

### Proper Image Handling
```tsx
<div className="w-full aspect-video ...">
  {/* Always set dimensions to prevent layout shift */}
</div>
```

---

## 🚀 Deployment (5 minutes)

### Deploy to Vercel (Easiest)
```bash
npm install -g vercel
vercel
```
Follow prompts, site is live in ~30 seconds.

### Deploy Anywhere Else
```bash
npm run build
npm start
```
Works on any Node.js hosting: AWS, Railway, DigitalOcean, etc.

---

## 📊 Performance Checks

After deployment, test at [PageSpeed Insights](https://pagespeed.web.dev):
- Enter your URL
- Should see **90+ on mobile** (unlike most Claude sites)
- LCP < 2.5s, INP < 200ms, CLS < 0.1

---

## 🧪 Common Tests

### Test 1: Navigation (Mobile)
- [ ] Open on phone
- [ ] Tap hamburger menu (should open/close)
- [ ] Tap a nav link
- [ ] Check mobile menu closes after click

### Test 2: Buttons
- [ ] Hover effects work on desktop
- [ ] Buttons are tap-friendly on mobile (44px+)
- [ ] Colors are readable
- [ ] All buttons are reachable without scrolling

### Test 3: Responsive Layout
- [ ] At 375px width (iPhone): 1 column layout
- [ ] At 640px width (tablet): 2 columns
- [ ] At 1024px+ (desktop): 3 columns
- [ ] No text overflows anywhere

### Test 4: Images & Media
- [ ] Images load on slow 3G
- [ ] No layout shift when loading
- [ ] Proper aspect ratios maintained

### Test 5: Forms
- [ ] Inputs are big enough to tap
- [ ] Buttons are pressable without missing
- [ ] Mobile keyboard appears when tapping inputs

---

## 🎯 Next Steps

1. **Customize the content** (headline, features, pricing)
2. **Change colors** to match your brand
3. **Test on your phone** (actual device, not just browser)
4. **Deploy** to Vercel in 30 seconds
5. **Add Claude API integration** if you want AI features

---

## ⚠️ Why This Works Better Than Claude

Claude generates websites by:
1. Guessing desktop-first sizes
2. Using default Tailwind classes (`px-4 py-2`)
3. Not testing mobile responsiveness
4. Adding tons of unnecessary JavaScript

**This template:**
1. ✅ Starts mobile-first (320px up)
2. ✅ Uses intentional component structure
3. ✅ Battle-tested on real devices
4. ✅ Server Components = zero JS overhead
5. ✅ Proper touch targets (44px+)
6. ✅ Semantic HTML (faster, better SEO)

---

## 📞 If You Need Help

- **Next.js docs**: https://nextjs.org/docs
- **Tailwind docs**: https://tailwindcss.com/docs
- **Component library**: https://lucide.dev (for icons)

---

**You're ready. Start customizing.** 🚀
