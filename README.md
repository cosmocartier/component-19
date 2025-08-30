# Telescope Image Scroll Animation

A sophisticated Next.js application that creates a premium scroll-triggered animation featuring a telescope-like zoom effect with multiple masked image layers. This project demonstrates advanced GSAP animations, smooth scrolling, and text reveal effects.

![Telescope Animation Demo](https://img.shields.io/badge/Animation-GSAP%20Powered-blue)
![Next.js](https://img.shields.io/badge/Next.js-15.4.5-black)
![React](https://img.shields.io/badge/React-19.1.0-blue)

## 🎯 Features

- **Multi-layer Image Animation**: 7 layered images with different scaling effects
- **Telescope Zoom Effect**: Images scale at different rates creating depth perception
- **Scroll-Triggered Animations**: Smooth animations triggered by scroll position
- **Text Reveal Effects**: Word-by-word text animation with split text
- **Smooth Scrolling**: Buttery-smooth scroll performance with Lenis
- **Responsive Design**: Mobile-friendly with adaptive text sizing
- **Mask Overlay Effects**: Custom PNG mask for sophisticated visual effects

## 🛠️ Technologies Used

- **Next.js 15.4.5** - React framework with App Router
- **React 19.1.0** - Latest React version
- **GSAP 3.13.0** - Professional animation library
- **@gsap/react 2.1.2** - React integration for GSAP
- **Lenis 1.3.8** - Smooth scrolling library
- **ScrollTrigger** - GSAP plugin for scroll-based animations
- **SplitText** - GSAP plugin for text splitting and animation

## 📁 Project Structure

```
component-19/
├── public/
│   ├── banner-img.jpg          # Main banner image
│   ├── banner-img-mask.png     # Mask overlay for visual effects
│   └── [other assets]
├── src/
│   └── app/
│       ├── page.js             # Main component with animations
│       ├── layout.js           # Root layout component
│       ├── globals.css         # Global styles
│       └── favicon.ico
├── package.json
├── next.config.mjs
└── jsconfig.json
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** 18.17 or later
- **npm** or **yarn** or **pnpm** or **bun**

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd component-19
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

## 🎨 How It Works

### Animation Sequence

1. **Hero Section**: Simple centered text introduction
2. **Banner Section**: Main animation area with pinned scrolling
3. **Outro Section**: Final centered text

### Banner Animation Details

The banner section creates a sophisticated telescope effect through:

- **Image Container Scaling**: Scales from 0 to full size based on scroll progress
- **Multi-layer Masks**: 7 image layers with different scaling rates (0.9, 0.7, 0.5, 0.3, 0.1, -0.1, -0.3)
- **Mask Overlay**: Uses `banner-img-mask.png` for visual effects
- **Text Animations**: 
  - Side text slides in from left and right
  - Main header animates word by word with staggered timing
- **Scroll Pinning**: Section remains fixed during animation (4x viewport height)

### Key Animation Parameters

- **Scroll Distance**: 4x viewport height for complete animation
- **Text Animation**: Triggers at 70-90% scroll progress
- **Layer Scaling**: Each mask layer scales at different rates
- **Smooth Interpolation**: 1-second scrub for smooth animation

## 🏗️ Build & Deployment

### Production Build

```bash
npm run build
# or
yarn build
# or
pnpm build
# or
bun build
```

### Start Production Server

```bash
npm start
# or
yarn start
# or
pnpm start
# or
bun start
```

### Deployment Options

#### 1. Vercel (Recommended)

The easiest way to deploy this Next.js app:

1. **Push to GitHub**
2. **Connect to Vercel**: Import your repository at [vercel.com](https://vercel.com)
3. **Automatic Deployment**: Vercel will automatically build and deploy

#### 2. Netlify

1. **Build Command**: `npm run build`
2. **Publish Directory**: `.next`
3. **Environment Variables**: None required

#### 3. Traditional Server Deployment

1. **Build the application**:
   ```bash
   npm run build
   ```

2. **Install PM2** (for process management):
   ```bash
   npm install -g pm2
   ```

3. **Start with PM2**:
   ```bash
   pm2 start npm --name "telescope-animation" -- start
   ```

4. **Setup Nginx** (example configuration):
   ```nginx
   server {
       listen 80;
       server_name your-domain.com;
       
       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }
   }
   ```

#### 4. Docker Deployment

Create a `Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

Build and run:
```bash
docker build -t telescope-animation .
docker run -p 3000:3000 telescope-animation
```

## 🔧 Configuration

### Environment Variables

No environment variables are required for this application.

### Customization

#### Changing the Banner Image

1. Replace `public/banner-img.jpg` with your image
2. Ensure the image has good contrast for the mask effect
3. Recommended size: 1920x1080 or larger

#### Modifying the Mask

1. Replace `public/banner-img-mask.png` with your custom mask
2. The mask should be a PNG with transparency
3. White areas will be visible, black areas will be hidden

#### Adjusting Animation Timing

Modify the scroll trigger parameters in `src/app/page.js`:

```javascript
ScrollTrigger.create({
  trigger: ".banner",
  start: "top top",
  end: `+=${window.innerHeight * 4}px`, // Adjust multiplier for longer/shorter animation
  pin: true,
  pinSpacing: true,
  scrub: 1, // Adjust for smoother/faster animation
  // ... rest of configuration
});
```

## 📱 Browser Support

- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+

## 🐛 Troubleshooting

### Common Issues

1. **Animations not working**
   - Ensure GSAP plugins are properly registered
   - Check browser console for errors
   - Verify all dependencies are installed

2. **Images not loading**
   - Check file paths in `public/` directory
   - Ensure image files exist and are accessible

3. **Scroll performance issues**
   - Reduce the number of mask layers
   - Lower the scroll distance multiplier
   - Check for other heavy scripts on the page

### Performance Optimization

- **Reduce mask layers** if performance is poor on mobile
- **Optimize images** before adding to `public/` directory
- **Use `will-change` CSS property** for better performance (already implemented)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Create an issue in the repository
- Check the GSAP documentation for animation questions
- Review Next.js documentation for framework-specific issues

---

**Built with ❤️ using Next.js and GSAP**
