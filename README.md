#!/usr/bin/env python3
"""Render the GitHub profile README cards as animated SVGs.

    python scripts/render_cards.py            # -> cards/        (animated, commit these)
    STATIC=1 python scripts/render_cards.py   # -> cards-static/ (final frame + preview.html)

Needs:  pip install fonttools   (Pillow optional, only for the portrait)
Reads:  data/contributions.json (override with DATA=path)

The cards are used through <img>, so they only use what works there: an inline
<style> with CSS keyframes, SMIL <animate>, and fonts subset with pyftsubset and
embedded as base64 WOFF data URIs. No scripts, no external requests.

Every element's resting style IS its final frame; keyframes only describe the
"from" state (fill-mode: backwards). So turning animation off, via STATIC=1 or
prefers-reduced-motion, leaves the finished card. SMIL can't be switched off by
CSS, so every SMIL element is purely decorative and sits in a `.smil` group
that is display:none under prefers-reduced-motion.
"""
from __future__ import annotations

import base64
import calendar
import datetime as dt
import html
import io
import json
import math
import os
import re
import shutil
import subprocess
import sys
import tempfile
import urllib.request
import zipfile
from pathlib import Path

from fontTools.ttLib import TTFont

# ───────────────────────────── config ──────────────────────────────
ROOT = Path(__file__).resolve().parent.parent
STATIC = os.environ.get("STATIC") == "1"
DATA_PATH = Path(os.environ.get("DATA", ROOT / "data" / "contributions.json"))
OUT_DIR = ROOT / ("cards-static" if STATIC else "cards")
FONT_DIR = ROOT / "fonts"

PROFILE = {
    "name": "Adarsh Kumar",
    "eyebrow": "hey there, I'm",
    "about": "CS student (class of 2028) who builds full-stack apps and ships them.",
}

# Colours and font come from the current profile README (Typing SVG + activity
# graph use A78BFA, Fira Code). Paste values from the site's CSS here to match it.
THEME = {
    "brand": "#A78BFA",
    "brand_light": "#DDD6FE",
    "bg": "#0D0A14",
    "bg2": "#1A1230",
    "text": "#EDE9FE",
    "muted": "#9C93B8",
    "border": "#2D2347",
}
FONTS = {400: "FiraCode-Regular.ttf", 600: "FiraCode-SemiBold.ttf"}
FONT_ZIP = "https://github.com/tonsky/FiraCode/releases/download/6.2/Fira_Code_v6.2.zip"
FONT_STACK = "'FC','Fira Code',ui-monospace,SFMono-Regular,Menlo,Consolas,monospace"

# Links live in README.md. These are only the labels drawn on the tiles.
TILES = [
    {"file": "tile-portfolio", "title": "Portfolio", "sub": "adarsh-portfolio-gamma-six.vercel.app", "icon": "globe"},
    {"file": "tile-linkedin", "title": "LinkedIn", "sub": "in/adarsh1807", "icon": "in"},
    {"file": "tile-repos", "title": "Repositories", "sub": "@Adarshhspeaks", "icon": "code"},
]

# stars / forks / language are filled from the JSON's "repos" list when present.
REPOS = [
    {"name": "hush",
     "desc": "Anonymous end-to-end encrypted chat rooms with replies, message deletion and dark mode.",
     "stack": ["React", "Node.js", "Express"]},
    {"name": "Hospital-management-system",
     "desc": "Role-based access, doctor scheduling, clinical records, pharmacy inventory and dynamic billing.",
     "stack": ["React", "Express", "PostgreSQL"]},
    {"name": "friend-quiz",
     "desc": "A playful quiz website for friends, with a live leaderboard and shareable score cards.",
     "stack": ["React", "Vite", "Express", "SQLite"]},
    {"name": "adarsh-portfolio",
     "desc": "Interactive 3D portfolio with WebGL particles and GSAP scroll animations.",
     "stack": ["React", "Three.js", "GSAP"]},
]

LANG_COLORS = {"JavaScript": "#f1e05a", "TypeScript": "#3178c6", "Python": "#3572A5",
               "Java": "#b07219", "HTML": "#e34c26", "CSS": "#563d7c"}

# Seconds before each card starts, so the page plays top to bottom.
T_HERO = 0.0
T_TILES = (0.55, 0.70, 0.85)
T_ACTIVITY = 1.25
T_REPO0, T_REPO_GAP = 1.80, 0.30
# graph starts after the last repo card (computed in main)

# ───────────────────────────── helpers ─────────────────────────────
def n(v: float) -> str:
    s = f"{v:.2f}".rstrip("0").rstrip(".")
    return s or "0"


def esc(s: str) -> str:
    return html.escape(s, quote=False)


def hex2rgb(h: str):
    h = h.lstrip("#")
    return tuple(int(h[i:i + 2], 16) for i in (0, 2, 4))


def mix(a: str, b: str, t: float) -> str:
    ra, rb = hex2rgb(a), hex2rgb(b)
    return "#%02x%02x%02x" % tuple(round(x + (y - x) * t) for x, y in zip(ra, rb))


def at(cls: str = "", name: str | None = None, delay: float = 0.0, dur: float = 0.7,
       origin: str | None = None, extra: str = "") -> str:
    """class/style attributes for an element, with an entrance animation unless STATIC."""
    classes = cls.split()
    style = extra
    if origin:
        classes.append(origin)
    if name and not STATIC:
        classes.append("a")
        style += f"animation-name:{name};animation-delay:{delay:.2f}s;animation-duration:{dur:.2f}s;"
    out = ""
    if classes:
        out += f' class="{" ".join(classes)}"'
    if style:
        out += f' style="{style}"'
    return out


def smil(inner: str) -> str:
    """Decorative SMIL. Omitted in STATIC; hidden under prefers-reduced-motion."""
    return "" if STATIC else f'<g class="smil">{inner}</g>'


def rrect_path(x, y, w, h, r) -> str:
    return (f"M{n(x + r)} {n(y)}H{n(x + w - r)}A{n(r)} {n(r)} 0 0 1 {n(x + w)} {n(y + r)}"
            f"V{n(y + h - r)}A{n(r)} {n(r)} 0 0 1 {n(x + w - r)} {n(y + h)}"
            f"H{n(x + r)}A{n(r)} {n(r)} 0 0 1 {n(x)} {n(y + h - r)}"
            f"V{n(y + r)}A{n(r)} {n(r)} 0 0 1 {n(x + r)} {n(y)}Z")


# ───────────────────────────── fonts ───────────────────────────────
def ensure_fonts() -> None:
    missing = [f for f in FONTS.values() if not (FONT_DIR / f).exists()]
    if not missing:
        return
    print(f"fonts/: downloading Fira Code ({', '.join(missing)})", file=sys.stderr)
    FONT_DIR.mkdir(exist_ok=True)
    with urllib.request.urlopen(FONT_ZIP, timeout=60) as r:
        zf = zipfile.ZipFile(io.BytesIO(r.read()))
    for f in missing:
        (FONT_DIR / f).write_bytes(zf.read(f"ttf/{f}"))


class Metrics:
    """Advance widths from the real font, so wrapping/fitting is exact."""

    def __init__(self):
        f = TTFont(FONT_DIR / FONTS[400])
        self.upm = f["head"].unitsPerEm
        self.cmap = f.getBestCmap()
        self.hmtx = f["hmtx"]

    def covers(self, ch: str) -> bool:
        return ord(ch) in self.cmap

    def width(self, s: str, size: float) -> float:
        total = 0.0
        for ch in s:
            g = self.cmap.get(ord(ch))
            total += (self.hmtx[g][0] / self.upm) if g else 0.6
        return total * size


M: Metrics  # set in main()


def fit(s: str, size: float, avail: float, floor: float = 8.0) -> float:
    w = M.width(s, size)
    return size if w <= avail else max(floor, round(size * avail / w, 1))


def wrap(s: str, size: float, avail: float, max_lines: int) -> list[str]:
    lines, cur = [], ""
    for word in s.split():
        t = f"{cur} {word}".strip()
        if cur and M.width(t, size) > avail:
            lines.append(cur)
            cur = word
        else:
            cur = t
    lines.append(cur)
    if len(lines) > max_lines:
        lines = lines[:max_lines]
        last = lines[-1]
        while last and M.width(last + "...", size) > avail:
            last = last[:-1]
        lines[-1] = last.rstrip() + "..."
    return lines


_subset_cache: dict = {}


def subset_b64(weight: int, chars: frozenset) -> str:
    key = (weight, chars)
    if key in _subset_cache:
        return _subset_cache[key]
    uni = ",".join(f"U+{ord(c):04X}" for c in sorted(chars | {" "}))
    cli = shutil.which("pyftsubset")
    cmd = [cli] if cli else [sys.executable, "-m", "fontTools.subset"]
    with tempfile.TemporaryDirectory() as td:
        out = Path(td) / "s.woff"
        subprocess.run(
            cmd + [str(FONT_DIR / FONTS[weight]), f"--unicodes={uni}", "--flavor=woff",
                   "--layout-features=", "--no-hinting", "--name-IDs=", f"--output-file={out}"],
            check=True, capture_output=True)
        b = base64.b64encode(out.read_bytes()).decode()
    _subset_cache[key] = b
    return b


# ───────────────────────────── card shell ──────────────────────────
class Card:
    def __init__(self, name: str, w: int, h: int, title: str, desc: str = "", radius: int = 16):
        self.name, self.w, self.h, self.title, self.desc, self.radius = name, w, h, title, desc, radius
        self.defs: list[str] = []
        self.body: list[str] = []

    def add(self, *parts: str) -> None:
        self.body.extend(parts)

    def shell(self) -> None:
        t, w, h, r = THEME, self.w, self.h, self.radius
        self.defs.append(
            f'<linearGradient id="bg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="{t["bg2"]}"/>'
            f'<stop offset="1" stop-color="{t["bg"]}"/></linearGradient>'
            f'<radialGradient id="glow" cx="0.92" cy="0" r="0.75"><stop offset="0" stop-color="{t["brand"]}" stop-opacity="0.20"/>'
            f'<stop offset="1" stop-color="{t["brand"]}" stop-opacity="0"/></radialGradient>'
            f'<pattern id="dots" width="16" height="16" patternUnits="userSpaceOnUse">'
            f'<circle cx="1" cy="1" r="0.8" fill="{t["brand"]}" fill-opacity="0.13"/></pattern>'
            f'<clipPath id="clip"><rect width="{w}" height="{h}" rx="{r}"/></clipPath>')
        self.add(
            f'<g clip-path="url(#clip)"><rect width="{w}" height="{h}" fill="url(#bg)"/>'
            f'<rect width="{w}" height="{h}" fill="url(#dots)"/><rect width="{w}" height="{h}" fill="url(#glow)"/></g>'
            f'<rect x=".5" y=".5" width="{w - 1}" height="{h - 1}" rx="{r}" fill="none" stroke="{t["border"]}"/>')

    def css(self, chars: frozenset) -> str:
        t = THEME
        faces = "".join(
            f"@font-face{{font-family:'FC';font-weight:{wt};font-style:normal;"
            f"src:url(data:font/woff;base64,{subset_b64(wt, chars)}) format('woff')}}"
            for wt in FONTS)
        base = (f"text{{font-family:{FONT_STACK};font-weight:400}}"
                f".w6{{font-weight:600}}.t{{fill:{t['text']}}}.m{{fill:{t['muted']}}}"
                f".b{{fill:{t['brand']}}}.bl{{fill:{t['brand_light']}}}"
                ".ox{transform-box:fill-box;transform-origin:0 50%}"
                ".oy{transform-box:fill-box;transform-origin:50% 100%}"
                ".oc{transform-box:fill-box;transform-origin:50% 50%}")
        if STATIC:
            return faces + base
        anim = (".a{animation-timing-function:cubic-bezier(.2,.7,.2,1);animation-fill-mode:backwards}"
                "@keyframes rise{from{opacity:0;transform:translateY(10px)}}"
                "@keyframes fade{from{opacity:0}}"
                "@keyframes gx{from{transform:scaleX(0)}}"
                "@keyframes gy{from{transform:scaleY(0)}}"
                "@keyframes pop{from{opacity:0;transform:scale(.86)}}"
                "@keyframes cell{from{opacity:0;transform:translateY(-5px)}}"
                "@keyframes draw{from{stroke-dashoffset:1}}"
                "@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}"
                ".smil{display:none}}")
        return faces + base + anim

    def render(self) -> str:
        body = "".join(self.body)
        chars: set[str] = set()
        for m in re.finditer(r"<text\b[^>]*>(.*?)</text>", body, re.S):
            chars |= set(html.unescape(re.sub(r"<[^>]+>", "", m.group(1))))
        for ch in sorted(chars):
            if ch.strip() and not M.covers(ch):
                print(f"warning: {self.name}: '{ch}' not in Fira Code, will fall back", file=sys.stderr)
        return (f'<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" '
                f'width="{self.w}" height="{self.h}" viewBox="0 0 {self.w} {self.h}" role="img" '
                f'aria-label="{html.escape(self.title)}">'
                f"<title>{esc(self.title)}</title>"
                + (f"<desc>{esc(self.desc)}</desc>" if self.desc else "")
                + f"<style>{self.css(frozenset(chars))}</style><defs>{''.join(self.defs)}</defs>{body}</svg>")


def T(x, y, s, size, cls="", anchor=None, fill=None, **anim) -> str:
    extra_attr = (f' text-anchor="{anchor}"' if anchor else "") + (f' fill="{fill}"' if fill else "")
    return f'<text x="{n(x)}" y="{n(y)}" font-size="{n(size)}"{extra_attr}{at(cls, **anim)}>{esc(s)}</text>'


# ───────────────────────────── data ────────────────────────────────
DATE_RE = re.compile(r"^\d{4}-\d{2}-\d{2}")


def _rec(d: dict):
    count = 0
    for k in ("contributionCount", "count", "contributions", "total", "value"):
        if k in d and isinstance(d[k], (int, float)):
            count = int(d[k])
            break
    return dt.date.fromisoformat(str(d["date"])[:10]), count


def _find_days(o):
    """Accepts the GitHub GraphQL calendar, [{date,count}], {date: count}, or weeks of days."""
    if isinstance(o, dict):
        if isinstance(o.get("weeks"), list):
            out = [_rec(d) for w in o["weeks"]
                   for d in (w if isinstance(w, list) else (w.get("contributionDays") or w.get("days") or []))]
            if out:
                return out
        keys = list(o)[:5]
        if keys and all(isinstance(k, str) and DATE_RE.match(k) for k in keys) \
                and all(isinstance(o[k], (int, float)) for k in keys):
            return [(dt.date.fromisoformat(k[:10]), int(v)) for k, v in o.items() if DATE_RE.match(k)]
        for v in o.values():
            r = _find_days(v)
            if r:
                return r
    elif isinstance(o, list) and o:
        if all(isinstance(x, dict) and "date" in x for x in o[:5]):
            return [_rec(x) for x in o]
        if all(isinstance(x, list) for x in o[:3]):
            flat = [d for w in o for d in w if isinstance(d, dict) and "date" in d]
            if flat:
                return [_rec(d) for d in flat]
        for v in o:
            r = _find_days(v)
            if r:
                return r
    return []


def _find_repos(o):
    if isinstance(o, dict):
        for k in ("repos", "repositories", "pinned", "featured"):
            v = o.get(k)
            if isinstance(v, dict) and isinstance(v.get("nodes"), list):
                v = v["nodes"]
            if isinstance(v, list):
                return v
        for v in o.values():
            if isinstance(v, dict):
                r = _find_repos(v)
                if r:
                    return r
    return []


def load_data():
    if not DATA_PATH.exists():
        sys.exit(f"error: {DATA_PATH} not found. Run the data-refresh workflow first, or set DATA=path.")
    raw = json.loads(DATA_PATH.read_text())
    recs = _find_days(raw)
    if not recs:
        sys.exit(f"error: no daily contribution records found in {DATA_PATH} "
                 "(expected GraphQL calendar weeks, [{date,count}] or {date: count}).")
    by_date: dict[dt.date, int] = {}
    for d, c in recs:
        by_date[d] = by_date.get(d, 0) + c
    first, last = min(by_date), max(by_date)
    days = [(first + dt.timedelta(i), by_date.get(first + dt.timedelta(i), 0))
            for i in range((last - first).days + 1)]
    repos = {}
    for r in _find_repos(raw):
        if not isinstance(r, dict) or "name" not in r:
            continue
        lang = r.get("language") or (r.get("primaryLanguage") or {}).get("name")
        repos[str(r["name"]).lower()] = {
            "stars": r.get("stargazers_count", r.get("stargazerCount", r.get("stars"))),
            "forks": r.get("forks_count", r.get("forkCount", r.get("forks"))),
            "language": lang if isinstance(lang, str) else None,
        }
    return days, repos


def compute(days):
    window = days[-365:]
    counts = [c for _, c in days]
    # streaks over everything we have; today may still be empty without breaking the streak
    longest = run = 0
    for c in counts:
        run = run + 1 if c > 0 else 0
        longest = max(longest, run)
    i = len(counts) - 1
    if i >= 0 and counts[i] == 0:
        i -= 1
    current = 0
    while i >= 0 and counts[i] > 0:
        current += 1
        i -= 1
    last = days[-1][0]
    months = []
    y, m = last.year, last.month
    for _ in range(12):
        months.append((y, m))
        m -= 1
        if m == 0:
            y, m = y - 1, 12
    months.reverse()
    per_month = {k: 0 for k in months}
    for d, c in days:
        if (d.year, d.month) in per_month:
            per_month[(d.year, d.month)] += c
    busiest = max(window, key=lambda x: (x[1], x[0]))
    return {
        "window": window,
        "total": sum(c for _, c in window),
        "active": sum(1 for _, c in window if c > 0),
        "span": len(window),
        "current": current,
        "longest": longest,
        "busiest": busiest,
        "months": [(calendar.month_abbr[mo], per_month[(yy, mo)]) for yy, mo in months],
    }


# ───────────────────────────── cards ───────────────────────────────
def load_portrait() -> str | None:
    p = next((q for e in ("jpg", "jpeg", "png", "webp") if (q := ROOT / "assets" / f"portrait.{e}").exists()), None)
    if not p:
        return None
    try:
        from PIL import Image, ImageOps
        im = ImageOps.fit(Image.open(p).convert("RGB"), (256, 256), Image.LANCZOS)
        buf = io.BytesIO()
        im.save(buf, "JPEG", quality=82, optimize=True)
        data, mime = buf.getvalue(), "image/jpeg"
    except ImportError:
        data = p.read_bytes()
        mime = "image/png" if p.suffix == ".png" else "image/webp" if p.suffix == ".webp" else "image/jpeg"
        if len(data) > 150_000:
            print("warning: portrait is large and Pillow is missing (pip install pillow); skipping it", file=sys.stderr)
            return None
    return f"data:{mime};base64,{base64.b64encode(data).decode()}"


def hero(t0: float) -> Card:
    W, H, pad = 840, 236, 48
    t = THEME
    c = Card("hero", W, H, f"{PROFILE['name']}: {PROFILE['about']}")
    c.shell()
    portrait = load_portrait()
    ring = 62
    cx, cy = W - pad - ring, H / 2
    avail = (cx - ring - 28 - pad) if portrait else (W - 2 * pad)
    about_size = min(17.5, fit(PROFILE["about"], 17.5, avail, 12))
    c.defs.append(
        f'<linearGradient id="ng" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="{t["text"]}"/>'
        f'<stop offset="1" stop-color="{t["brand"]}"/></linearGradient>'
        f'<linearGradient id="bar" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="{t["brand"]}"/>'
        f'<stop offset="1" stop-color="{t["brand_light"]}"/></linearGradient>'
        f'<linearGradient id="rg" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="{t["brand_light"]}"/>'
        f'<stop offset="1" stop-color="{t["brand"]}" stop-opacity="0"/></linearGradient>')
    c.add(T(pad, 72, PROFILE["eyebrow"], 15, "b", name="rise", delay=t0 + 0.15))
    c.add(T(pad, 132, PROFILE["name"], 52, "w6", fill="url(#ng)", name="rise", delay=t0 + 0.30, dur=0.8))
    c.add(f'<rect x="{pad}" y="150" width="72" height="4" rx="2" fill="url(#bar)"'
          f'{at("", name="gx", delay=t0 + 0.75, dur=0.6, origin="ox")}/>')
    c.add(T(pad, 192, PROFILE["about"], about_size, "m", name="rise", delay=t0 + 0.95))
    cur_x = pad + M.width(PROFILE["about"], about_size) + 6
    c.add(smil(f'<rect x="{n(cur_x)}" y="{n(192 - about_size * 0.8)}" width="8" height="{n(about_size)}" rx="1" fill="{t["brand"]}" opacity="0">'
               f'<animate attributeName="opacity" values="1;0;1" dur="1.1s" begin="{n(t0 + 1.9)}s" repeatCount="indefinite"/></rect>'))
    if portrait:
        c.defs.append(f'<clipPath id="pc"><circle cx="{n(cx)}" cy="{n(cy)}" r="{ring - 10}"/></clipPath>')
        c.add(f'<g{at("", name="pop", delay=t0 + 0.55, dur=0.7, origin="oc")}>'
              f'<circle cx="{n(cx)}" cy="{n(cy)}" r="{ring}" fill="none" stroke="{t["brand"]}" stroke-opacity=".35" stroke-width="2"/>'
              + smil(f'<circle cx="{n(cx)}" cy="{n(cy)}" r="{ring}" fill="none" stroke="url(#rg)" stroke-width="3" '
                     f'stroke-linecap="round" stroke-dasharray="130 {n(2 * math.pi * ring)}" opacity="0">'
                     f'<set attributeName="opacity" to="1" begin="{n(t0 + 1.2)}s"/>'
                     f'<animateTransform attributeName="transform" type="rotate" from="0 {n(cx)} {n(cy)}" '
                     f'to="360 {n(cx)} {n(cy)}" dur="9s" repeatCount="indefinite"/></circle>')
              + f'<image x="{n(cx - ring + 10)}" y="{n(cy - ring + 10)}" width="{2 * (ring - 10)}" height="{2 * (ring - 10)}" '
                f'preserveAspectRatio="xMidYMid slice" clip-path="url(#pc)" xlink:href="{portrait}"/></g>')
    return c


def tile(spec: dict, t0: float) -> Card:
    W, H = 272, 104
    t = THEME
    c = Card(spec["file"], W, H, f"{spec['title']}: {spec['sub']}", radius=14)
    c.shell()
    c.add(f'<path d="{rrect_path(.75, .75, W - 1.5, H - 1.5, 13.5)}" pathLength="1" fill="none" stroke="{t["brand"]}" '
          f'stroke-opacity=".55" stroke-width="1.5" stroke-linecap="round"'
          f'{at("", name="draw", delay=t0 + 0.10, dur=1.1, extra="stroke-dasharray:1;")}/>')
    ix, iy = 20, 20
    icon = {
        "globe": (f'<circle cx="18" cy="18" r="9" fill="none" stroke="{t["brand"]}" stroke-width="1.6"/>'
                  f'<ellipse cx="18" cy="18" rx="4" ry="9" fill="none" stroke="{t["brand"]}" stroke-width="1.6"/>'
                  f'<path d="M9 18h18" stroke="{t["brand"]}" stroke-width="1.6"/>'),
        "in": T(18, 24, "in", 17, "b w6", anchor="middle"),
        "code": T(18, 23, "</>", 14, "b w6", anchor="middle"),
    }[spec["icon"]]
    c.add(f'<g transform="translate({ix} {iy})"{at("", name="pop", delay=t0 + 0.25, dur=0.6, origin="oc")}>'
          f'<rect width="36" height="36" rx="10" fill="{t["brand"]}" fill-opacity=".12" stroke="{t["brand"]}" stroke-opacity=".3"/>'
          f'{icon}</g>')
    c.add(T(66, 44, spec["title"], 16, "t w6", name="rise", delay=t0 + 0.20))
    sub_size = min(10.5, fit(spec["sub"], 10.5, W - 40))
    c.add(T(20, 88, spec["sub"], sub_size, "m", name="rise", delay=t0 + 0.32))
    arrow = (f'<path d="M0 12L12 0M3 0h9v9" fill="none" stroke="{t["brand_light"]}" stroke-width="1.6" '
             f'stroke-linecap="round" stroke-linejoin="round"/>')
    c.add(f'<g transform="translate({W - 20 - 12} 26)"{at("", name="fade", delay=t0 + 0.45)}>{arrow}'
          + smil('<animateTransform attributeName="transform" type="translate" values="0 0;2 -2;0 0" '
                 f'dur="2.4s" begin="{n(t0 + 1.8)}s" repeatCount="indefinite"/>') + "</g>")
    return c


def activity(t0: float, st: dict) -> Card:
    W, H, pad = 840, 332, 44
    t = THEME
    c = Card("activity", W, H, "Contributions per month",
             f"Current streak {st['current']} days, {st['active']} active days, busiest day {st['busiest'][1]} contributions.")
    c.shell()
    c.defs.append(f'<linearGradient id="barg" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="{t["brand"]}"/>'
                  f'<stop offset="1" stop-color="{t["brand"]}" stop-opacity=".45"/></linearGradient>')
    c.add(T(pad, 46, "Contributions per month", 15, "t w6", name="rise", delay=t0))
    c.add(T(W - pad, 46, "last 12 months", 12, "m", anchor="end", name="fade", delay=t0 + 0.05))

    bd, bn = st["busiest"]
    blocks = [
        ("CURRENT STREAK", f"{st['current']}", " days", f"longest {st['longest']} days"),
        ("ACTIVE DAYS", f"{st['active']}", " days", f"of the last {st['span']}"),
        ("BUSIEST DAY", f"{bn}", " contributions", f"{calendar.month_abbr[bd.month]} {bd.day}, {bd.year}"),
    ]
    gap, bw, by, bh = 16, (W - 2 * pad - 2 * 16) / 3, 66, 84
    for i, (label, val, unit, sub) in enumerate(blocks):
        x, d = pad + i * (bw + gap), t0 + 0.12 + i * 0.12
        c.add(f'<g{at("", name="rise", delay=d)}>'
              f'<rect x="{n(x)}" y="{by}" width="{n(bw)}" height="{bh}" rx="12" fill="{t["brand"]}" fill-opacity=".07" '
              f'stroke="{t["brand"]}" stroke-opacity=".22"/>'
              + T(x + 16, by + 24, label, 10.5, "m")
              + f'<text x="{n(x + 16)}" y="{by + 54}" font-size="28" class="bl w6">{esc(val)}'
                f'<tspan font-size="12" class="m" font-weight="400">{esc(unit)}</tspan></text>'
              + T(x + 16, by + 74, sub, 11, "m") + "</g>")
        if i == 0 and st["current"] > 0:
            c.add(smil(f'<circle cx="{n(x + bw - 20)}" cy="{by + 20}" r="3" fill="{t["brand"]}" opacity="0">'
                       f'<animate attributeName="r" values="3;5.5;3" dur="1.8s" begin="{n(d + 0.8)}s" repeatCount="indefinite"/>'
                       f'<animate attributeName="opacity" values="1;.3;1" dur="1.8s" begin="{n(d + 0.8)}s" repeatCount="indefinite"/></circle>'))

    base_y, max_h, top = 292, 100, 192
    months = st["months"]
    peak = max(v for _, v in months) or 1
    slot, barw = (W - 2 * pad) / 12, 34
    c.add(f'<path d="M{pad} {base_y + .5}H{W - pad}" stroke="{t["border"]}"{at("", name="fade", delay=t0 + 0.35)}/>')
    for i, (label, v) in enumerate(months):
        x = pad + i * slot + (slot - barw) / 2
        h = max(3.0, v / peak * max_h)
        last = i == len(months) - 1
        d = t0 + 0.45 + i * 0.06
        c.add(f'<rect x="{n(x)}" y="{n(base_y - h)}" width="{barw}" height="{n(h)}" rx="6" fill="url(#barg)"'
              f'{"" if last else " fill-opacity=" + chr(39) + ".78" + chr(39)}'
              f'{at("", name="gy", delay=d, dur=0.7, origin="oy")}/>')
        c.add(T(x + barw / 2, base_y - h - 7, f"{v}", 11, "bl w6" if last else "m", anchor="middle",
                name="fade", delay=d + 0.45, dur=0.5))
        c.add(T(x + barw / 2, base_y + 22, label, 11, "bl" if last else "m", anchor="middle",
                name="fade", delay=t0 + 0.40 + i * 0.03))
    return c


def repo_card(spec: dict, meta: dict | None, t0: float) -> Card:
    W, pad = 840, 28
    t = THEME
    lines = wrap(spec["desc"], 13, W - 2 * pad - 28, 2)
    desc_y0 = 76
    chips_y = desc_y0 + 20 * (len(lines) - 1) + 18
    H = chips_y + 22 + 26
    c = Card(f"repo-{spec['name']}", W, int(H), f"{spec['name']}: {spec['desc']}")
    c.shell()
    c.add(f'<rect x="0" y="24" width="4" height="{int(H) - 48}" rx="2" fill="{t["brand"]}"'
          f'{at("", name="gy", delay=t0, dur=0.7, origin="oy")}/>')
    # repo glyph + name
    c.add(f'<g transform="translate({pad + 4} 29)"{at("", name="rise", delay=t0 + 0.05)}>'
          f'<path d="M1.5 2.5Q1.5 .75 3.25 .75H13V15H3.25Q1.5 15 1.5 13.25Z M1.5 13.25Q1.5 11.5 3.25 11.5H13" '
          f'fill="none" stroke="{t["brand"]}" stroke-width="1.5" stroke-linejoin="round"/></g>')
    c.add(T(pad + 28, 42, spec["name"], 18, "bl w6", name="rise", delay=t0 + 0.08))
    # stars / forks / language, right-aligned
    items = []
    if meta:
        if meta.get("forks") is not None:
            items.append(("fork", str(meta["forks"])))
        if meta.get("stars") is not None:
            items.append(("star", str(meta["stars"])))
        if meta.get("language"):
            items.append(("lang", meta["language"]))
    x = W - pad
    for kind, label in items:
        w = M.width(label, 12)
        c.add(T(x, 40, label, 12, "m", anchor="end", name="fade", delay=t0 + 0.25))
        ix = x - w - 8
        if kind == "star":
            sx = ix - 6.5
            pts = " ".join(
                f"{n(sx + (6.5 if k % 2 == 0 else 2.7) * math.cos(-math.pi / 2 + k * math.pi / 5))},"
                f"{n(36 + (6.5 if k % 2 == 0 else 2.7) * math.sin(-math.pi / 2 + k * math.pi / 5))}"
                for k in range(10))
            c.add(f'<polygon points="{pts}" fill="none" stroke="{t["muted"]}" stroke-width="1.3" '
                  f'stroke-linejoin="round"{at("", name="fade", delay=t0 + 0.25)}/>')
            x = ix - 13 - 16
        elif kind == "fork":
            c.add(f'<g transform="translate({n(ix - 12)} 29)" fill="none" stroke="{t["muted"]}" stroke-width="1.3"{at("", name="fade", delay=t0 + 0.25)}>'
                  '<circle cx="2.5" cy="2.5" r="2"/><circle cx="9.5" cy="2.5" r="2"/><circle cx="6" cy="12" r="2"/>'
                  '<path d="M2.5 4.5V6Q2.5 8 6 8Q9.5 8 9.5 6V4.5M6 8V10"/></g>')
            x = ix - 12 - 16
        else:
            col = LANG_COLORS.get(label, t["brand"])
            c.add(f'<circle cx="{n(ix - 4.5)}" cy="36" r="4.5" fill="{col}"{at("", name="fade", delay=t0 + 0.25)}/>')
            x = ix - 9 - 16
    for i, ln in enumerate(lines):
        c.add(T(pad + 4, desc_y0 + 20 * i, ln, 13, "m", name="rise", delay=t0 + 0.15 + i * 0.05))
    cx = pad + 4
    for i, label in enumerate(spec["stack"]):
        cw = M.width(label, 11) + 20
        d = t0 + 0.28 + i * 0.07
        c.add(f'<g{at("", name="rise", delay=d)}><rect x="{n(cx)}" y="{chips_y}" width="{n(cw)}" height="22" rx="11" '
              f'fill="{t["brand"]}" fill-opacity=".10" stroke="{t["brand"]}" stroke-opacity=".3"/>'
              + T(cx + cw / 2, chips_y + 15, label, 11, "bl", anchor="middle") + "</g>")
        cx += cw + 8
    return c


def graph(t0: float, st: dict) -> Card:
    W, pad = 840, 44
    t = THEME
    window = st["window"]
    first = window[0][0]
    lead = (first.weekday() + 1) % 7  # Sunday-first columns, like GitHub
    cells = [None] * lead + [c for _, c in window]
    weeks = -(-len(cells) // 7)
    x0, y0 = 72, 94
    pitch = min(14.0, (W - x0 - 36) / weeks)
    cs = pitch - 3
    gh = 7 * pitch - 3
    nz = sorted(c for _, c in window if c > 0)
    q = [nz[int(len(nz) * f)] for f in (0.25, 0.5, 0.75)] if nz else [1, 2, 3]
    ramp = [mix(t["bg"], t["brand"], 0.11)] + [mix(t["bg"], t["brand"], f) for f in (0.30, 0.52, 0.76)] + [t["brand"]]

    def level(v):
        return 0 if v == 0 else 1 if v <= q[0] else 2 if v <= q[1] else 3 if v <= q[2] else 4

    H = int(y0 + gh + 52)
    c = Card("graph", W, H, "Contribution graph",
             f"{st['total']} contributions in the last year, shown as a weekly grid.")
    c.shell()
    c.defs.append(f'<linearGradient id="scan" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="{t["brand_light"]}" stop-opacity="0"/>'
                  f'<stop offset=".5" stop-color="{t["brand_light"]}" stop-opacity=".28"/>'
                  f'<stop offset="1" stop-color="{t["brand_light"]}" stop-opacity="0"/></linearGradient>')
    c.add(T(pad, 46, "Contribution graph", 15, "t w6", name="rise", delay=t0))
    c.add(T(W - pad, 46, f"{st['total']:,} contributions in the last year", 12, "m", anchor="end", name="fade", delay=t0 + 0.05))
    for label, row in (("Mon", 1), ("Wed", 3), ("Fri", 5)):
        c.add(T(pad, y0 + row * pitch + cs - 1, label, 10, "m", name="fade", delay=t0 + 0.2))
    last_label_col = -10
    for wk in range(weeks):
        col = cells[wk * 7:(wk + 1) * 7]
        idx = next((i for i, v in enumerate(col) if v is not None), None)
        if idx is None:
            continue
        d = window[max(0, wk * 7 + idx - lead)][0]
        prev = window[max(0, wk * 7 + idx - lead - 7)][0] if wk else None
        if (prev is None or prev.month != d.month) and wk - last_label_col >= 3:
            c.add(T(x0 + wk * pitch, y0 - 10, calendar.month_abbr[d.month], 10, "m", name="fade", delay=t0 + 0.2 + wk * 0.012))
            last_label_col = wk
    for wk in range(weeks):
        rects = []
        for r, v in enumerate(cells[wk * 7:(wk + 1) * 7]):
            if v is None:
                continue
            rects.append(f'<rect x="{n(x0 + wk * pitch)}" y="{n(y0 + r * pitch)}" width="{n(cs)}" height="{n(cs)}" '
                         f'rx="2.5" fill="{ramp[level(v)]}"/>')
        c.add(f'<g{at("", name="cell", delay=t0 + 0.15 + wk * 0.018, dur=0.5, origin="oc")}>{"".join(rects)}</g>')
    x_end = x0 + weeks * pitch
    c.add(smil(f'<rect x="0" y="{n(y0 - 4)}" width="70" height="{n(gh + 8)}" fill="url(#scan)" opacity="0">'
               f'<set attributeName="opacity" to="1" begin="{n(t0 + 1.6)}s"/>'
               f'<animateTransform attributeName="transform" type="translate" values="{n(x0 - 70)} 0;{n(x_end)} 0;{n(x_end)} 0" '
               f'keyTimes="0;0.4;1" dur="8s" begin="{n(t0 + 1.6)}s" repeatCount="indefinite"/></rect>'))
    # legend
    ly = y0 + gh + 30
    lw = M.width("Less", 10) + 8 + 5 * cs + 4 * 3 + 8 + M.width("More", 10)
    lx = W - pad - lw
    parts = [T(lx, ly + cs - 1, "Less", 10, "m")]
    px = lx + M.width("Less", 10) + 8
    for i in range(5):
        parts.append(f'<rect x="{n(px + i * (cs + 3))}" y="{n(ly)}" width="{n(cs)}" height="{n(cs)}" rx="2.5" fill="{ramp[i]}"/>')
    parts.append(T(px + 5 * cs + 4 * 3 + 8, ly + cs - 1, "More", 10, "m"))
    c.add(f'<g{at("", name="fade", delay=t0 + 1.1)}>{"".join(parts)}</g>')
    return c


# ───────────────────────────── main ────────────────────────────────
def preview_html(files: dict[str, list[str]]) -> str:
    img = lambda f, w="100%": f'<img src="{f}.svg" alt="{f}" width="{w}">'
    rows = [
        f"<p>{img('hero')}</p>",
        "<p>" + "\n".join(img(f, "32.5%") for f in files["tiles"]) + "</p>",
        f"<p>{img('activity')}</p>",
        *[f"<p>{img(f)}</p>" for f in files["repos"]],
        f"<p>{img('graph')}</p>",
    ]
    return ("<!doctype html><meta charset=utf-8><title>cards preview (STATIC=1, final frame)</title>"
            "<style>body{margin:0;background:#0d1117;display:flex;justify-content:center}"
            "main{width:838px;padding:24px 0;text-align:center}p{margin:0 0 12px}img{vertical-align:top}"
            "@media (prefers-color-scheme:light){body{background:#fff}}</style><main>" + "\n".join(rows) + "</main>")


def main() -> None:
    global M
    ensure_fonts()
    M = Metrics()
    days, repo_meta = load_data()
    st = compute(days)

    cards: list[Card] = [hero(T_HERO)]
    cards += [tile(s, T_TILES[i]) for i, s in enumerate(TILES)]
    cards.append(activity(T_ACTIVITY, st))
    for i, r in enumerate(REPOS):
        cards.append(repo_card(r, repo_meta.get(r["name"].lower()), T_REPO0 + i * T_REPO_GAP))
    cards.append(graph(T_REPO0 + len(REPOS) * T_REPO_GAP + 0.1, st))

    OUT_DIR.mkdir(exist_ok=True)
    for old in OUT_DIR.glob("*.svg"):  # drop cards for repos removed from REPOS
        old.unlink()
    for card in cards:
        svg = card.render()
        (OUT_DIR / f"{card.name}.svg").write_text(svg, encoding="utf-8")
        print(f"{OUT_DIR.name}/{card.name}.svg  {len(svg) / 1024:.1f} KB")
    if STATIC:
        (OUT_DIR / "preview.html").write_text(preview_html({
            "tiles": [s["file"] for s in TILES],
            "repos": [f"repo-{r['name']}" for r in REPOS]}), encoding="utf-8")
        print(f"open {OUT_DIR.name}/preview.html and screenshot it")


if __name__ == "__main__":
    main()
