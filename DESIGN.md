---
name: OwnersLane
description: A measured city survey sheet for direct owner property discovery.
colors:
  page: "#f2f0e8"
  surface: "#fbfaf6"
  surface-soft: "#e7ece6"
  ink: "#173c40"
  soft: "#455e5d"
  muted: "#5c706d"
  line: "#bdc9c1"
  accent: "#167c7d"
  accent-strong: "#145759"
  accent-soft: "#dce8e0"
  success: "#2f6953"
  survey-brass: "#8b6834"
  focus: "#8b6834"
typography:
  display:
    fontFamily: "Overpass, Arial, sans-serif"
    fontSize: "clamp(44px, 5.4vw, 68px)"
    fontWeight: 500
    lineHeight: 1.04
    letterSpacing: "-.015em"
  headline:
    fontFamily: "Overpass, Arial, sans-serif"
    fontSize: "clamp(32px, 3.8vw, 48px)"
    fontWeight: 500
    lineHeight: 1.12
    letterSpacing: "-.015em"
  title:
    fontFamily: "Overpass, Arial, sans-serif"
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.28
    letterSpacing: "-.015em"
  body:
    fontFamily: "Overpass, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Overpass, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.2
rounded:
  control: "4px"
  tab: "7px"
  card: "8px"
  panel: "12px"
spacing:
  content-gutter: "32px"
  section: "80px"
components:
  store-button:
    backgroundColor: "#263335"
    textColor: "#ffffff"
    rounded: "{rounded.control}"
    padding: "10px 16px"
    height: "48px"
  survey-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "24px"
  section-tab:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.soft}"
    rounded: "{rounded.tab}"
    padding: "7px 12px"
    height: "36px"
  app-dialog:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.panel}"
    padding: "34px 30px 26px"
---

# Design System: OwnersLane

## Overview
**Creative North Star: “The City Survey Sheet”**

OwnersLane is drawn as a legible locality plan: warm survey stock, civic teal ink, measured rules, and small brass points of orientation. That measured language runs through the page, from the locality index and app preview to pricing comparisons, the FAQ, app prompt, and contact footer. Real product and property imagery supplies the evidence; the layout gives it an orderly frame.

The page favors readable plates and clear routes over decorative map graphics. Thin dividers, restrained surface changes, and indexed controls make a long marketing page navigable without implying fabricated map data. Benefit content uses an unnumbered, open layout; process numbers belong to the five-step how-it-works sequence.

**Key Characteristics:**
- Warm paper fields, deep teal type, and fine survey lines.
- Overpass signage-like sans typography and compact numeric labels.
- Parcel-like regions, inset product imagery, and indexed selection controls.

## Colors
The palette uses low-glare paper neutrals with civic teal as the main signal and brass reserved for orientation and keyboard focus.

### Primary
- **Civic Teal** (#167c7d): Progress and selected process markers.
- **Deep Teal** (#145759): Strong actions, links, and selected controls.
- **Pale Teal Wash** (#dce8e0): Quiet selected surfaces and icon grounds.
- **Survey Green** (#2f6953): Confirmation marks and positive process cues.
- **Survey Brass** (#8b6834): Small orientation details and focus outlines.

### Neutral
- **Survey Stock** (#f2f0e8): Main page and section background.
- **Drafting White** (#fbfaf6): Cards, controls, and dialog surfaces.
- **Soft Plan Wash** (#e7ece6): Secondary panels and locality strip.
- **Ink Teal** (#173c40): Headings and primary text.
- **Survey Text** (#455e5d): Body copy and supporting labels.
- **Muted Notation** (#5c706d): Secondary metadata and quiet indices.
- **Measured Rule** (#bdc9c1): Dividers and outlined surfaces.

### Named Rules
**The Survey Stock Rule.** Keep the page grounded in warm stock, teal ink, and fine neutral rules; reserve brass for focus and small orientation cues.

## Typography
**Display / Body / Label Fonts:** Overpass with Arial, sans-serif fallback. The locally served Overpass face carries headings and body alike, so hierarchy comes from scale, weight, and spacing rather than a display serif.

### Hierarchy
- **Display** (500, clamp(44px, 5.4vw, 68px), 1.04, -.015em): Main hero statement.
- **Headline** (500, clamp(32px, 3.8vw, 48px), 1.12, -.015em): Major section headings.
- **Title** (500, 20px, 1.28, -.015em): Subheadings and component titles.
- **Body** (400, 16px, 1.55): General copy; dense component copy is commonly 14–15px.
- **Label** (500, 14px, 1.2): Navigation and control labels; compact metadata can be 12–13px.

Use lining and tabular numerals where values are compared or calculated.

## Layout
The desktop content frame is capped at 1200px with 32px side gutters. Major sections use about 80px vertical padding, with responsive adjustments. The hero uses a weighted two-column grid and a 40–96px responsive gap; how-it-works pairs a product inset with five ruled steps. At narrower widths these compositions become a single reading column. The 68px sticky header anchors section navigation. Layout breakpoints include 980px, 860px, 720px, 520px, and a 420px store-button adjustment.

The benefits area uses open, unnumbered text rows rather than numbered benefit tiles. The footer remains a four-column grid on wide screens, changes to two columns through tablet widths, and stacks its brand and contact groups on smaller screens. The trust credential strip becomes a single column on phones, with issuer and credential details arranged inline where space allows.

## Elevation & Depth
Depth is mostly tonal and structural: fine borders define regions, with a restrained teal-tinted shadow used on cards and overlays. The product preview and floating help box use stronger shadows to distinguish their inset or floating role.

**Shadow Vocabulary**
- `0 3px 12px rgba(23, 60, 64, .09)` — recurring card shadow.
- `0 14px 30px rgba(23, 60, 64, .12)` — product preview.
- `0 12px 28px rgba(23,60,64,.18)` — floating help box.
- `0 8px 20px rgba(23, 60, 64, .12)` — mobile menu.

## Shapes
Controls use precise 4px corners and cards use 8px corners. Larger overlays, the app prompt, and selected pricing cards use 12px corners in the final stylesheet. Benefit and process content favor open ruled regions over enclosing every item in a card. Borders are generally one pixel in the measured line color; circular controls are used where their function calls for a point or handle.

## Components
**Buttons.** App store choices are dark, compact rectangular links (minimum 176px wide and 48px high, with 10px 16px padding). They shift to deep teal and lift 1px on hover. On narrow screens they shrink and wrap to fit. The prompt's “Continue to website” action is understated and underlined. Focus uses a visible brass outline with offset.

**Navigation.** The sticky 68px header pairs the company mark with section links and a filled action. It has a bottom rule and lightly translucent blurred paper surface. Mobile navigation uses a compact menu panel. Links move to deep teal on hover.

**Tabs and chips.** Segmented tabs sit in a soft-wash bordered bed. Controls are at least 36px high; selected tabs use drafting white and ink text with a slight shadow. FAQ filter chips use a thin outlined treatment; selected chips take pale teal wash and deep teal text.

**Cards and comparisons.** The benefit area is an unnumbered set of open text rows, without enclosing benefit cards. FAQ cards use drafting white, measured borders, 8px corners, and the recurring soft shadow. The savings calculator is a larger 12px panel with 28px padding. Pricing and trust comparisons favor aligned columns and horizontal rules, with teal emphasis for the OwnersLane column.

**Signature component — App prompt.** A warm-surface native dialog frames the company mark, concise app explanation, store destinations, and a clear continue action, with no kicker label. Desktop shows both store buttons; the mobile chooser stacks them. A dark teal scrim isolates the prompt. Close, store, and continue actions remain keyboard operable.

**Signature component — Process plan.** The how-it-works section sets a real app screenshot in a soft survey inset beside five numbered steps. Thin horizontal rules divide the steps; the active step receives a pale wash and teal leading rule, with its number filled deep teal.

**Focus and motion.** Interactive elements use a visible 3px brass outline with offset. Hover and selection transitions are short and use the shared cubic-bezier easing. Reduced-motion rules suppress nonessential animation.

## Do's and Don'ts

### Do:
- **Do** use the warm stock (#f2f0e8), drafting white (#fbfaf6), and measured rules (#bdc9c1) to structure page regions.
- **Do** use Overpass and the observed 1200px content cap with 32px gutters.
- **Do** keep focus visible with the established brass outline and preserve reduced-motion behavior.
- **Do** use teal fills for primary actions and selected states, keeping lighter teal for quiet selected surfaces.

### Don't:
- **Don't** introduce a second display typeface or decorative serif hierarchy; the implemented system uses Overpass throughout.
- **Don't** turn every region into a floating card; benefit rows, comparisons, and process steps use open ruled layouts.
- **Don't** add map coordinates, location pins, or other location details beyond the page's actual imagery and content.
