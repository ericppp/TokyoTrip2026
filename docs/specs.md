# v1.0 UI Style Spec (Morandi Blue Travel Planner)

This spec describes the v1.0 mobile web UI for “Morandi Blue Travel Planner.”
It is based on the provided reference layout and standardizes colors, typography,
spacing, and components for consistent implementation.

## 1. Device & Screen Specs
- Base size: 393 x 852 px (iPhone 15 Pro ratio)
- Responsive range: 360 px to 430 px width
- Safe area: 44 px top (notch / dynamic island), 34 px bottom (system bar)

## 2. Global Styles

### 2.1 Color Palette
| Token | Hex | Usage |
| --- | --- | --- |
| Primary | #8E9AAF | Tabs, icon backgrounds, key headings |
| Background | #F8F9FA | Page background |
| Surface | #E8EDF3 | Card backgrounds |
| Accent | #6D788D | Lines, minor headings |
| Text | #2D3436 | Main text for contrast |

### 2.2 Typography
- Font family: PingFang TC (iOS), Roboto (Android), sans-serif
- Spot name: 22 px / Bold
- Time label: 20 px / Bold
- Title / date: 18 px / Medium
- Secondary info: 14 px / Regular

## 3. Page Specs

### 3.1 Summary Page
- Hero image: 16:9 ratio, square bottom edge to connect with tabs
- Daily list blocks:
  - Radius: 12 px
  - Spacing: 12 px between blocks, 16 px page padding
  - Visual: text-only with 4 px Morandi blue accent bar on the left

### 3.2 Daily Itinerary Page
- Tabs:
  - Active: Morandi blue background + white text
  - Inactive: light gray background + blue text
  - Radius: 20 px (pill)
- Map:
  - Height: ~250 px
  - Radius: 16 px
- Itinerary cards:
  - Radius: 16 px
  - Shadow: subtle, rgba(0,0,0,0.05)
- Timeline line:
  - 2 px dashed
  - Color: #CED4DA

### 3.3 Packing List Page
- Category header:
  - Background: Morandi blue bar
  - Radius: 8 px
  - Text: white, bold
- List items:
  - Square corners
  - 0.5 px light gray separators
  - Left-aligned text with 24 px left padding

## 4. Icons & UI Elements
- Spot icon:
  - 28 px circle
  - Morandi blue background
  - White 16 px minimal icon
- Transport icon:
  - Line icon, no background
  - Size 20 px
- Navigation button:
  - Right-aligned per spot
  - 24 px rounded square, gray-blue
- Luggage button:
  - Fixed at top-right
  - 36 px Morandi blue circle with white suitcase silhouette

## 5. Interaction Rules
- All tap targets must provide feedback: opacity to 0.7 on press

## 6. Summary Table
| Element | Style | Reference |
| --- | --- | --- |
| Main radius | Cards, map, tabs | 12-16 px |
| Small radius | Icons, accent bars | 4-8 px |
| Time text | Bold / Primary | 20 px |
| Place text | Bold / Text | 22 px |
| Background tones | Muted cool | #F8F9FA, #E8EDF3 |
| Horizontal padding | Page sides | 16-20 px |

## 7. Future Extension Hooks
- Add theme variants (e.g., seasonal palettes)
- Add component states (loading, empty, error)
- Add accessibility targets (min 44 px tap area, contrast checks)

## 8. Open Questions
- Should the hero image support captions?
- Do we need dark mode for later versions?
- Is there a multi-day filter or search?
