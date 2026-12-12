<p align="center">
  <img src="assets/banner.svg" width="100%" alt="HageSan Portfolio - client site in HTML, CSS and JavaScript" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-live,_in_progress-0a0a12?style=for-the-badge&labelColor=ff2e88&color=0a0a12" alt="Status: live, in progress" />
  <img src="https://img.shields.io/badge/HTML5-0a0a12?style=for-the-badge&logo=html5&logoColor=00f0ff" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-0a0a12?style=for-the-badge&logo=css&logoColor=ff2e88" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-0a0a12?style=for-the-badge&logo=javascript&logoColor=00f0ff" alt="JavaScript" />
</p>

A portfolio page I built for my client [HageSan](https://www.instagram.com/hagesanja/), made to sit at the centre of their social media presence.

> [!NOTE]
> The site is already hosted, but it's still under construction.

## `> cat brief.txt`

The client needed a single page that is light, loads fast, and is easy to hand over: swapping a link or a photo shouldn't need a CMS, a framework or a hosting platform. So the whole site is one self-contained HTML file.

## `> ls ./features`

| Feature | What it does |
|---|---|
| Social link list | Outbound links. Instagram is live; YouTube, Facebook, TikTok and Snapchat are ready to switch on as those channels launch. |
| Collaboration contact | A `mailto:` link with the subject line already filled in, so brand and collab requests arrive ready to answer instead of as a blank email. |
| Animated SVG | Inline SVG, animated and positioned by a small self-contained script. |

## `> cat stack.txt`

| Part | Choice | Why |
|---|---|---|
| Markup, style, script | Plain HTML5, CSS3 and vanilla JavaScript | No libraries or frameworks to update or break |
| Fonts | Google Fonts: Cormorant Garamond (headings), Mulish (body) | The only thing loaded from outside |
| Hosting | One file plus one image | Can be dropped onto almost any host |

## `> run`

Open `hagesanja/hagesan.html` in any browser. It works on its own; it only loads its fonts from Google Fonts.

```text
hagesanja/
├── hagesan.html      # the whole site: markup, styles and script in one file
└── images/
    └── IMG_5541.jpg  # profile portrait
```

## License

MIT

---

<sub><code>// client work by <a href="https://github.com/1mTojii">1mTojii</a>.</code></sub>
