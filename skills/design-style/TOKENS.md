# Tokens as CSS

The five styles as CSS custom properties, copied from the [live demo](https://ajibsbaba.github.io/defense-tech-design-skill/) ([source](https://github.com/AjibsBaba/defense-tech-design-skill/blob/gh-pages/index.html)). Copy the block for the chosen style onto `:root` (drop the `[data-style]` selector) as the starting stylesheet. The display and heading sizes use `clamp()`, scaling from a 375px phone to a 1440px desktop. Each style file (`INDUSTRIAL.md` and so on) explains where each value comes from.

```css
[data-style="inst"] {
  --sans:"Inter",system-ui,sans-serif;
  --mono:var(--sans);
  --ink:#1E1F2B;
  --ink-ui:#1E2124;
  --text-2:#666;
  --bg:#fff;
  --surface:#F3F3F3;
  --line:#AAAAAA;
  --dark:#1E2124;
  --on-dark:#fff;
  --r-btn:0px;
  --r-card:6px;
  --r-chip:2px;
  --r-img:6px;
  --display:clamp(44px, 3.4vw + 31px, 80px);
  --display-lh:1;
  --display-tr:-.05em;
  --display-w:400;
  --h2:clamp(32px, 1.5vw + 26px, 48px);
  --h2-lh:1.2;
  --h2-tr:-.042em;
  --h2-w:400;
  --body:16px;
  --label:10px;
  --label-tr:.05em;
  --label-w:400;
  --sec:clamp(64px, 3.4vw + 51px, 100px);
  --ease:.3s ease;
  --btn-h:40px;
}

[data-style="ind"] {
  --sans:"Archivo",Helvetica,Arial,sans-serif;
  --mono:"JetBrains Mono",monospace;
  --ink:#010101;
  --ink-ui:#010101;
  --text-2:#505544;
  --bg:#F1F0EA;
  --surface:#8E9291;
  --line:rgba(1,1,1,.3);
  --dark:#010101;
  --on-dark:#fff;
  --r-btn:2px;
  --r-card:2px;
  --r-chip:2px;
  --r-img:2px;
  --display:clamp(40px, 5.3vw + 20px, 96px);
  --display-lh:1;
  --display-tr:-.02em;
  --display-w:400;
  --h2:clamp(36px, 1.9vw + 29px, 56px);
  --h2-lh:1.1;
  --h2-tr:-.02em;
  --h2-w:700;
  --body:16px;
  --label:12px;
  --label-tr:.04em;
  --label-w:500;
  --sec:clamp(64px, 4.5vw + 47px, 112px);
  --ease:.3s ease-out;
  --btn-h:40px;
}

[data-style="ai"] {
  --sans:"Manrope",system-ui,sans-serif;
  --mono:"Geist Mono",monospace;
  --ink:#000;
  --ink-ui:#000;
  --text-2:#575757;
  --bg:#fff;
  --surface:#EAEAEA;
  --line:#C7C7C7;
  --dark:#193A29;
  --on-dark:#fff;
  --r-btn:8px;
  --r-card:16px;
  --r-chip:4px;
  --r-img:0px;
  --display:clamp(32px, 3vw + 21px, 64px);
  --display-lh:1.05;
  --display-tr:-.01em;
  --display-w:400;
  --h2:clamp(28px, 1.1vw + 24px, 40px);
  --h2-lh:1.25;
  --h2-tr:-.01em;
  --h2-w:400;
  --body:16px;
  --label:11px;
  --label-tr:.05em;
  --label-w:400;
  --sec:clamp(64px, 3vw + 53px, 96px);
  --ease:.3s cubic-bezier(.4,0,.2,1);
  --btn-h:40px;
}

[data-style="cine"] {
  --sans:"D-DIN","Barlow",Arial,sans-serif;
  --mono:"Roboto Mono",monospace;
  --ink:rgb(240,240,250);
  --ink-ui:#fff;
  --text-2:rgba(240,240,250,.7);
  --bg:#000;
  --surface:rgba(240,240,250,.1);
  --line:rgba(240,240,250,.3);
  --dark:#000;
  --on-dark:rgb(240,240,250);
  --r-btn:2px;
  --r-card:0px;
  --r-chip:2px;
  --r-img:0px;
  --display:clamp(38px, 3vw + 27px, 70px);
  --display-lh:1.05;
  --display-tr:0;
  --display-w:400;
  --h2:clamp(32px, 2.25vw + 24px, 56px);
  --h2-lh:1.08;
  --h2-tr:0;
  --h2-w:400;
  --body:16px;
  --label:12px;
  --label-tr:.09em;
  --label-w:700;
  --sec:96px;
  --ease:.58s cubic-bezier(.16,1,.3,1);
  --btn-h:42px;
}

[data-style="term"] {
  --sans:"Inter",system-ui,sans-serif;
  --mono:"Geist Mono",monospace;
  --ink:#fff;
  --ink-ui:#fff;
  --text-2:rgba(255,255,255,.6);
  --bg:#000;
  --surface:#141414;
  --line:rgba(255,255,255,.08);
  --dark:#000;
  --on-dark:#fff;
  --r-btn:0px;
  --r-card:0px;
  --r-chip:0px;
  --r-img:0px;
  --display:clamp(24px, .75vw + 21px, 32px);
  --display-lh:1.25;
  --display-tr:-.01em;
  --display-w:500;
  --h2:clamp(24px, .75vw + 21px, 32px);
  --h2-lh:1.25;
  --h2-tr:-.01em;
  --h2-w:500;
  --body:16px;
  --label:14px;
  --label-tr:0;
  --label-w:500;
  --sec:96px;
  --ease:.15s cubic-bezier(.4,0,.2,1);
  --btn-h:32px;
}
```
