# TripMind UI/UX Guidelines

## Design System: Material You

### Color Palette

**Primary Colors**:
- White (#FFFFFF) - Main background
- Light Gray (#F5F5F5) - Secondary background
- Soft Blue (#E8F4F8) - Accent
- Soft Green (#E8F5E9) - Positive actions

**Text Colors**:
- Primary Text: #212121 (on light backgrounds)
- Secondary Text: #757575
- Disabled Text: #BDBDBD

**Accent Colors** (Soft Pastels):
- Soft Purple: #E1BEE7
- Soft Orange: #FFE0B2
- Soft Pink: #F8BBD0
- Soft Teal: #B2DFDB

### Typography

```
Font Family: Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI'

Heading 1: 32px, bold, line-height 1.2
Heading 2: 24px, bold, line-height 1.3
Heading 3: 20px, semi-bold, line-height 1.4
Body Large: 16px, regular, line-height 1.5
Body Normal: 14px, regular, line-height 1.5
Caption: 12px, regular, line-height 1.4
```

### Spacing System

```
Base unit: 8px

XS: 4px
S: 8px
M: 16px
L: 24px
XL: 32px
XXL: 48px
```

### Component Library

#### Card Component
```jsx
<Card
  elevation="low" // 0-4
  padding="M"
  borderRadius="12px"
>
  {children}
</Card>
```

#### Button Component
```jsx
<Button
  variant="filled" | "outlined" | "text"
  size="small" | "medium" | "large"
  disabled={false}
  onClick={handler}
>
  Label
</Button>
```

#### Input Field
```jsx
<TextField
  label="Destination"
  type="text"
  placeholder="Enter city or country"
  value={value}
  onChange={handler}
  error={false}
  helperText=""
/>
```

#### Map Container
```jsx
<MapContainer
  center={[48.8566, 2.3522]}
  zoom={12}
  pins={pins}
  onPinClick={handler}
/>
```

### Layout Grid

```
Desktop: 12 columns
Tablet: 8 columns
Mobile: 4 columns

Gutter: 16px
Margin: 16px
```

## Screens & Layouts

### Bottom Navigation

```
┌─────────────────────────────┐
│                             │
│      Main Content Area      │
│                             │
└─────────────────────────────┘
┌─────────────────────────────┐
│ 🗺️  📋  🤖  👤              │
│ Map  Itinerary Chat Profile │
└─────────────────────────────┘
```

### Map Screen

```
┌─────────────────────────────┐
│ 🔍 [Search] ⚙️              │
├─────────────────────────────┤
│                             │
│         Interactive Map     │
│      [Pins with icons]      │
│                             │
├─────────────────────────────┤
│ 🔘 Attractions 🍽️  Hotels   │
│ 📸 Photos     👁️ Hidden     │
└─────────────────────────────┘
```

### Itinerary Screen

```
┌─────────────────────────────┐
│ Trip: Paris (5 days)        │
├─────────────────────────────┤
│ Day 1 - Explore Old Paris   │
│ ├─ 08:00 Breakfast          │
│ ├─ 09:30 Louvre Museum      │
│ ├─ 13:00 Lunch              │
│ └─ 14:00 Seine Cruise       │
│                             │
│ Day 2 - Champs Elysees      │
│ ├─ 08:00 Breakfast          │
│ ├─ 09:00 Shopping           │
│ └─ ...                      │
└─────────────────────────────┘
```

### AI Chat Screen

```
┌─────────────────────────────┐
│ TripMind Assistant          │
├─────────────────────────────┤
│ Welcome! I'm your travel    │
│ companion. Ask me anything! │
│                             │
│ [Quick Actions]             │
│ • What to do now?           │
│ • Plan for 2 hours          │
│ • Suggest dinner            │
│                             │
├─────────────────────────────┤
│ [Message Input Box]         │
│ [Mic Icon] [Send]           │
└─────────────────────────────┘
```

## Animations

- **Fade In**: 300ms, ease-out
- **Slide In**: 400ms, ease-out
- **Scale**: 200ms, ease-out
- **Loading Spinner**: continuous, 2s loop
- **Bottom Sheet**: 400ms, cubic-bezier

## Accessibility

- Minimum touch target: 44x44px
- Color contrast ratio: 4.5:1 for text
- ARIA labels for all interactive elements
- Screen reader support
- Keyboard navigation
- Focus indicators

## Dark Mode

- Background: #121212
- Surface: #1E1E1E
- Text: #FFFFFF
- Soft Accent: #404040

## Responsive Breakpoints

```
Mobile: 360px - 599px
Tablet: 600px - 959px
Desktop: 960px+
```
