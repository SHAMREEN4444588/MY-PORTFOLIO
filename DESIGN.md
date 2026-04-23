# Design Brief

## Direction
**Neon Noir** — Premium AI engineer portfolio with deep navy backgrounds and vibrant neon accents creating a high-energy, tech-forward aesthetic.

## Tone
High-energy tech-forward futurism executed with restraint — neon gradient accents used strategically for emphasis, not decoration everywhere.

## Differentiation
Glassmorphic cards with layered glow effects and animated gradient text overlays reinforce AI/ML innovation narrative while maintaining premium sophistication.

## Color Palette

| Token      | OKLCH              | Role                                  |
|------------|-------------------|---------------------------------------|
| background | 0.10 0.02 280     | Deep navy canvas                     |
| foreground | 0.95 0.01 280     | Near-white body text                 |
| card       | 0.16 0.025 280    | Translucent dark blue surface       |
| primary    | 0.72 0.22 200     | Cyan/electric blue CTAs & highlights |
| accent     | 0.65 0.28 310     | Neon purple secondary emphasis       |
| muted      | 0.20 0.02 280     | Subtle backgrounds                  |
| success    | 0.68 0.24 150     | Neon green data accent              |

## Typography
- Display: **Space Grotesk** — Geometric, futuristic, tech-forward AI branding
- Body: **General Sans** — Clean, contemporary, highly legible UI text
- Scale: hero `text-6xl font-bold tracking-tight`, h2 `text-4xl font-bold tracking-tight`, body `text-base leading-relaxed`

## Elevation & Depth
Layered glassmorphism with subtle cyan/purple glows; depth through transparency, backdrop-filter blur, and contextual shadow hierarchy.

## Structural Zones

| Zone    | Background              | Border                    | Notes                              |
|---------|------------------------|--------------------------|----------------------------------|
| Header  | glass + gradient border | 1px cyan/purple gradient | Fixed navbar with blur           |
| Content | bg-background          | —                         | Alternating sections              |
| Cards   | glass with glow        | 1px border + glow shadow | Hover scale + intensify glow     |
| Footer  | bg-secondary           | 1px border-t              | Contact & social info            |

## Spacing & Rhythm
Section padding `py-16 md:py-24`, card gap `gap-6`, micro-spacing uses `space-y-3`; alternating section backgrounds create visual rhythm without cluttering.

## Component Patterns
- **Buttons**: Glass effect + cyan glow, hover scale 1.05 + intensify glow, rounded-lg
- **Cards**: Glassmorphic with inset highlights, hover shadow-glow-cyan/purple, transition-smooth
- **Text**: Gradient overlays on hero/section titles using cyan→purple blend

## Motion
- Entrance: fade-up 0.6s on scroll via Intersection Observer
- Hover: scale-in 0.4s + glow-pulse for CTAs, card scale 1.02 + shadow intensify
- Decorative: gradient-shift 8s on hero text, floating particles optional

## Constraints
- No full-page gradients; depth via layering and transparency instead
- Neon accents reserved for CTAs, highlights, and data visualization
- Body text always oklch tokens; never arbitrary hex or rgba
- Glassmorphic cards only on strategic surfaces (hero, portfolio, services)

## Signature Detail
Animated gradient text on hero heading (cyan→purple→green) with subtle glow halo, reinforcing AI/ML innovation and premium craftsmanship through typography rather than graphics.
