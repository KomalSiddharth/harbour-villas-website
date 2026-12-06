HARBOR VILLAS (DEMO) - how to use
1. Open index.html in a browser (needs internet for fonts, GSAP, Lenis).
2. Everything you will ever change is in the CONFIG object near the bottom of index.html:
   brandName, whatsappNumber (currently a fictional demo number), celestlUrl, villas, prices, images, videos, text (EN / ID).
3. Replace images: change the URLs in CONFIG.media and CONFIG.villas[].image. Use files next to index.html, e.g. 'media/hero.jpg'.
   Keep ratios: hero 16:9, villa cards any (cropped to fit), team 1:1.
4. Videos: CONFIG.media.heroVideo and CONFIG.media.pinnedVideo (mp4, muted). Empty = photo with slow zoom.
5. Publish: drag the folder into Netlify Drop (app.netlify.com/drop) or Vercel.
6. Images currently are AI-generated Stitch placeholders hosted by Google; they may stop loading. Replace before sharing widely.
