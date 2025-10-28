# ICRA 2024 Research Paper Website

En professionell webbplats för forskningsrapporten "Autonomous 3D Exploration in Large-Scale Environments with Dynamic Obstacles" baserad på [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template).

# New Information:

https://ieeexplore.ieee.org/document/10610996/citations?tabFilter=papers#citations

@INPROCEEDINGS{10610996,
  author={Wiman, Emil and Widén, Ludvig and Tiger, Mattias and Heintz, Fredrik},
  booktitle={2024 IEEE International Conference on Robotics and Automation (ICRA)}, 
  title={Autonomous 3D Exploration in Large-Scale Environments with Dynamic Obstacles}, 
  year={2024},
  volume={},
  number={},
  pages={2389-2395},
  keywords={Three-dimensional displays;Autonomous systems;Benchmark testing;Planning;Collision avoidance;Robots},
  doi={10.1109/ICRA57147.2024.10610996}}

https://github.com/LudvigWiden/daeplanner

https://www.youtube.com/watch?v=uFQ_ha519sk

https://arxiv.org/abs/2310.17977

## Användning

Öppna `index.html` i din webbläsare för att se resultatet. Du kan:
- Dubbelklicka på `index.html` 
- Eller köra: `xdg-open index.html` (Linux)

## Struktur

```
icra_2024_website/
├── index.html              # Huvudfil med allt innehåll
├── static/
│   ├── css/               # Alla CSS-stilar
│   ├── js/                # JavaScript-funktionalitet
│   ├── images/            # Bilder (carousel, teaser etc.)
│   ├── videos/            # Video-filer
│   └── pdfs/              # PDF-dokument (paper, poster)
└── template.png           # Original inspirationsbild
```

## Anpassning

### 1. Uppdatera innehåll

Redigera `index.html` och sök efter `TODO` eller placeholder-text:

- **Paper-titel**: Rad 189 - `<h1 class="title is-1 publication-title">`
- **Författare**: Rad 190-211 - Lägg till dina medförfattare
- **Institution**: Rad 213-215 - Uppdatera din institution
- **Länkar**: Rad 222-272 - Uppdatera länkar till Paper, Code, Video, arXiv, IEEE
- **BibTeX**: Rad 375-392 - Uppdatera BibTeX-citation

### 2. Lägg till dina filer

- **Bilder**: Lägg bilder i `static/images/` och uppdatera sökvägarna i HTML
- **Videos**: Lägg videor i `static/videos/` 
- **PDF**: Lägg ditt paper och poster i `static/pdfs/`
- **Favicon**: Ersätt `static/images/favicon.ico` med ditt eget

### 3. Anpassa meta-taggar (SEO och social media)

Uppdatera meta-taggar i `<head>`-sektionen (rad 8-48):
- Rad 8: `meta name="title"` - Din titel
- Rad 9: `meta name="description"` - Beskrivning för Google
- Rad 18: `og:title` - Titel för social media
- Rad 20: `og:url` - Din webbplats URL
- Rad 21: `og:image` - Förhandsgranskningsbild (1200x630px)
- Rad 41-45: `citation_author` - Författare för Google Scholar

Skapa en 1200x630px bild för social media (Twitter, LinkedIn, Facebook) och spara som `static/images/social_preview.png`.

**Font:** Sidan använder Inter typsnitt från Google Fonts (rad 88).

## Deployment

### Alternativ 1: GitHub Pages

1. Pusha koden till en GitHub-repository
2. Gå till Settings > Pages i din repo
3. Välj branch och Save
4. Din webbplats blir tillgänglig på `https://username.github.io/repo-name`

### Alternativ 2: emilwiman.com

För att publicera på `emilwiman.com/<paper-name>`:

1. Kopiera alla filer till din webbserver
2. Skapa en undermapp, t.ex. `/public_html/icra-2024/`
3. Säkerställ att `index.html` finns i mappen
4. Webbplatsen blir tillgänglig på `emilwiman.com/icra-2024`

### Alternativ 3: Netlify eller Vercel

1. Pusha kod till GitHub
2. Anslut repository till Netlify/Vercel
3. Deploy automatiskt vid varje commit

## Funktioner

✅ Modern, ren design med Inter-typsnitt (font weight 800)  
✅ Responsiv design för mobil, tablet och desktop  
✅ Teaser video med banner  
✅ PDF-poster visning  
✅ BibTeX-citation med kopieringsknapp  
✅ Scroll-to-top knapp  
✅ SEO-optimering (Google Scholar, social media)  
✅ Strukturerad data för sökmotorer  
✅ Länkar till Paper, Code, Video, arXiv, och IEEE  
✅ Författare visas i en rad  

## Komponenter du kan använda eller ta bort

I `index.html` kan du:

**Kommentera ut eller ta bort sektioner du inte behöver:**
- Teaser video (rad 281-307)
- Abstract (rad 310-337)
- Poster (rad 344-359)
- BibTeX (rad 362-385)

**Varje sektion är självständig** - ta bort rad-parentesen `<section>...</section>` för att dölja den.

## Tips

- **Bilder**: Komprimera med [TinyPNG](https://tinypng.com)
- **Videos**: Använd YouTube för stora filer (>10MB)
- **PDF**: Kontrollera att ditt paper är tillgängligt
- **Testa på mobil**: Använd browser developer tools för att simulera olika enheter

## Hjälp

Om du behöver hjälp med något, kolla:
- [Academic Project Page Template](https://github.com/eliahuhorwitz/Academic-project-page-template)
- [Bulma CSS Framework](https://bulma.io/documentation/)
- [Font Awesome Icons](https://fontawesome.com/icons)

## Licens

Detta projekt använder Creative Commons Attribution-ShareAlike 4.0 International License.

