# username.github.io

A modern personal website with Vercel Speed Insights integration for real-time performance monitoring.

## Features

- 🚀 **Vercel Speed Insights** - Real-time performance monitoring
- 📊 **Core Web Vitals** - Track LCP, FID, CLS, and more
- 🎨 **Modern Design** - Clean and responsive UI
- ⚡ **Fast Loading** - Optimized static HTML
- 📱 **Mobile Responsive** - Works great on all devices

## Getting Started

### Prerequisites

- A Vercel account ([sign up for free](https://vercel.com/signup))
- Node.js installed (for local development)

### Setup Instructions

1. **Enable Speed Insights in Vercel Dashboard**
   - Go to your [Vercel dashboard](https://vercel.com/dashboard)
   - Select your project
   - Click on the **Speed Insights** tab
   - Click **Enable**

2. **Deploy to Vercel**
   
   The easiest way to deploy this site is to connect your GitHub repository to Vercel:
   
   - Push this code to your GitHub repository
   - Import the project in Vercel
   - Vercel will automatically deploy your site
   
   Alternatively, use the Vercel CLI:
   
   ```bash
   npm i -g vercel
   vercel deploy
   ```

3. **Verify Speed Insights**
   
   After deployment, check that Speed Insights is working:
   - Visit your deployed site
   - Open browser DevTools → Network tab
   - Look for the request to `/_vercel/speed-insights/script.js`
   - If present, Speed Insights is successfully integrated! ✅

### Local Development

To run the site locally:

```bash
# Using Python 3
python -m http.server 3000

# Or using Node.js http-server
npx http-server -p 3000
```

Then open http://localhost:3000 in your browser.

## Speed Insights Implementation

This project uses the **HTML implementation** of Vercel Speed Insights, which doesn't require installing the `@vercel/speed-insights` npm package.

The implementation is in `index.html`:

```html
<!-- Vercel Speed Insights -->
<script>
    window.si = window.si || function () { (window.siq = window.siq || []).push(arguments); };
</script>
<script defer src="/_vercel/speed-insights/script.js"></script>
```

### What Gets Tracked

Speed Insights automatically tracks:
- **Largest Contentful Paint (LCP)** - Loading performance
- **First Input Delay (FID)** - Interactivity
- **Cumulative Layout Shift (CLS)** - Visual stability
- **First Contentful Paint (FCP)** - Initial rendering
- **Time to First Byte (TTFB)** - Server response time

### Viewing Your Data

1. Go to your [Vercel dashboard](https://vercel.com/dashboard)
2. Select your project
3. Click the **Speed Insights** tab
4. View real-time performance metrics from your visitors

## Project Structure

```
username.github.io/
├── index.html          # Main HTML file with Speed Insights
├── package.json        # Project metadata
└── README.md          # This file
```

## Learn More

- [Vercel Speed Insights Documentation](https://vercel.com/docs/speed-insights)
- [Core Web Vitals](https://web.dev/vitals/)
- [Vercel Deployment Docs](https://vercel.com/docs)

## License

MIT
