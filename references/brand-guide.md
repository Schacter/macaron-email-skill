# Macaron Email Brand Guide

## Color Palette (extracted from macaron.im official site)

| Token | Hex | Usage |
|---|---|---|
| `--brand-gradient` | `linear-gradient(98deg, #FFC300 0%, #FF5A70 50%, #F63B3B 100%)` | Primary CTA buttons, hero accents |
| `--brand-gold` | `#FFC300` | Gradient start, highlight accents |
| `--brand-pink` | `#FF5A70` | Gradient mid, links, active states |
| `--brand-red` | `#F63B3B` | Gradient end, urgency accents |
| `--bg-cream` | `#FFFDF7` | Page background (warm off-white) |
| `--bg-warm` | `#f9f7f1` | Section background, alternating blocks |
| `--bg-card` | `#FFFFFF` | Card surface |
| `--bg-soft` | `#f7f5ef` | Inner card / soft surface |
| `--border-soft` | `#E8E5DC` | Card borders, dividers |
| `--text-primary` | `#1B1B1D` | Headlines, primary text |
| `--text-secondary` | `#595856` | Body copy |
| `--text-muted` | `#ABAAA6` | Captions, footer, P.S. |
| `--text-hover` | `#3D352F` | Hover state for text links |

## Typography

- **Headlines**: `Georgia, 'Times New Roman', serif` — weight 400, letter-spacing 0.5px
- **Body / UI**: `'Helvetica Neue', Helvetica, Arial, sans-serif`
- **Body size**: 17px, line-height 29px
- **Caption size**: 13–14px, line-height 21–24px
- **Footer size**: 12px, line-height 20px

## Layout

- **Outer container**: 600px max-width, `border-radius: 28px`, `box-shadow: 0 18px 50px rgba(0,0,0,0.08)`
- **Inner cards**: `border-radius: 14–16px`, background `--bg-soft` or `#f8f5f0`
- **Page padding**: 40px top/bottom, 56px horizontal on cards
- **Card spacing**: 12px between grid items

## CTA Button

- Background: `--brand-gradient` or solid `--brand-pink` (#FF5A70)
- Text: white, 17px, weight 600
- Border-radius: 30px (pill)
- Padding: 16px 46px
- Shadow: `0 8px 20px rgba(255,90,112,0.35)`
- Outlook fallback: `v:roundrect` with `fillcolor="#FF5A70"`

## Logo

- Image: `https://macaron-system.oss-ap-southeast-1.aliyuncs.com/image/favicon.png`
- Size: 40×40px
- Wordmark: "Macaron" in Georgia 24px, color `--text-primary`

## Standard Links

| Link | URL |
|---|---|
| Open App / Homepage | `https://macaronop.onelink.me/vyDZ/y4l01170` |
| Discord | `https://discord.gg/Stvd7Hv6K2` |
| Contact Email | `mailto:contact@macaron.im` |
| Unsubscribe | `{{unsubscribe_url}}` (template variable) |

For marketing and lifecycle emails, use `{{unsubscribe_url}}` in the visible footer
when the sending system provides it. `List-Unsubscribe` and
`List-Unsubscribe-Post` are sender-level headers and should be configured by the
delivery system rather than written into the HTML body.

## Email Client Compatibility

- All styles inline
- `[if mso]` VML block for Outlook button fallback
- `table`-based layout (not div/flex) for Gmail/Outlook compatibility
- No external CSS, no web fonts, no JavaScript
- Emoji used for icons (universal compatibility)

## Language

- Default: English
- No P.S. unless explicitly requested
- Footer: `© Macaron` (no year, no address)
