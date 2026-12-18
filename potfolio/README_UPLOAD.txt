UPLOAD KAISE KAREIN
-------------------
Is zip ko pehle EXTRACT karein. Phir neeche ki saari files/folder upload karein
(zip khud upload na karein, jab tak hosting zip extract karna na bole):

  index.html      <- main website (zaroori, naam badalna mat)
  images/         <- saari photos (zaroori, folder ka naam same rahe)
  404.html        <- galat link par dikhne wala page (optional)
  robots.txt      <- Google ke liye (optional)

Hosting ke root folder me daalein (cPanel me public_html).
index.html aur images folder ek hi jagah, saath-saath hone chahiye.

Free options: Netlify Drop (poora folder drag karein), GitHub Pages, Cloudflare Pages.

Baad me badalna ho to index.html Notepad me kholein, upar CONFIG me
instagram / whatsapp / email / portfolioPdf likhein. Photo badalni ho to
images folder me wahi naam (hero.jpg, about.jpg ...) se replace karein.
PDF ke liye files/portfolio.pdf rakhein aur CONFIG me portfolioPdf: "files/portfolio.pdf" likhein.
