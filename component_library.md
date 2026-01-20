# UI Component Library Index

> **Generated**: January 20, 2026
> **Location**: `demo/frontend/src/shared/components/ui/`
> **Total Components**: 8

## Overview

This document provides a comprehensive index of all UI components available in the shared component library. Components are designed following atomic design principles, with a focus on reusability, accessibility, and theme integration.

---

## Component Catalog

### 1. AppHeader

**Type**: Navigation / Layout Component
**Figma Node**: 244:4922
**Files**: `AppHeader/`

#### Description
A generic, reusable header/navigation bar component for application-wide use. Displays a logo on the left and user section on the right, with optional center content and action slots.

#### Key Features
- Logo text or custom logo slot
- User avatar with initials fallback
- Optional center content slot (navigation, tabs)
- Optional actions slot (notifications, settings)
- 3 height variants: compact (48px), default (64px), tall (80px)
- 3 visual variants: default, outlined, elevated
- Loading and error states
- Fully responsive

#### Props
```typescript
interface AppHeaderProps {
  logoText?: string;
  logoSlot?: ReactNode;
  avatarSrc?: string;
  userName?: string;
  userSlot?: ReactNode;
  centerSlot?: ReactNode;
  actionsSlot?: ReactNode;
  height?: 'compact' | 'default' | 'tall';
  variant?: 'default' | 'outlined' | 'elevated';
  loading?: boolean;
  error?: string;
  onLogoClick?: () => void;
  onUserClick?: () => void;
}
```

#### Usage Example
```tsx
<AppHeader
  logoText="Vertical Farming Control Panel"
  userName="John Smith"
  avatarSrc="/avatar.jpg"
  onLogoClick={() => navigate('/')}
  onUserClick={() => setMenuOpen(true)}
/>
```

#### Documentation
- Main file: `AppHeader.tsx`
- Styles: `AppHeader.styles.ts`
- Stories: `AppHeader.stories.tsx` (13 stories)
- Types: `types.ts`
- Docs: `demo/frontend/docstrings/244_4922.md`

---

### 2. ContentCard

**Type**: Container / Layout Component
**Figma Node**: 244:4580
**Files**: `ContentCard/`

#### Description
A generic, reusable card container component that provides a flexible foundation for displaying content. Offers multiple visual variants, customizable spacing, and optional header/footer sections.

#### Key Features
- 4 visual variants: default, outlined, elevated, flat
- 4 padding options: none, small, medium, large
- 4 border radius options: none, small, medium, large
- Optional header and footer slots
- Customizable dimensions
- Clickable card support with hover effects
- Loading and error states
- Fully responsive

#### Props
```typescript
interface ContentCardProps {
  children: ReactNode;
  variant?: 'default' | 'outlined' | 'elevated' | 'flat';
  padding?: 'none' | 'small' | 'medium' | 'large';
  borderRadius?: 'none' | 'small' | 'medium' | 'large';
  maxWidth?: string | number;
  height?: string | number;
  loading?: boolean;
  error?: string;
  onClick?: () => void;
  headerSlot?: ReactNode;
  footerSlot?: ReactNode;
}
```

#### Usage Example
```tsx
<ContentCard variant="elevated" padding="medium">
  <Typography variant="h5">Card Title</Typography>
  <Typography>Card content goes here...</Typography>
</ContentCard>
```

#### Use Cases
- Dashboard widgets
- Form containers
- Content sections
- Notification cards
- Feature cards with images
- Any grouped content needing visual separation

#### Documentation
- Main file: `ContentCard.tsx`
- Styles: `ContentCard.styles.ts`
- Stories: `ContentCard.stories.tsx` (15+ stories)
- Types: `types.ts`
- Docs: `demo/frontend/docstrings/244_4580.md`

---

### 3. MetricsChartCard

**Type**: Data Visualization / Metrics Component
**Figma Node**: 244:4131
**Files**: `MetricsChartCard/`

#### Description
A generic, reusable card component for displaying metrics with time-based chart visualization. Combines a prominent metric display, time period selection tabs, and an interactive bar chart.

#### Key Features
- Prominent metric value display with unit
- Time period tabs (Week, Month, Quarter, Year)
- Interactive bar chart with hover effects
- Automatic chart scaling
- 3 visual variants: default, outlined, elevated
- Controlled/uncontrolled time period modes
- Custom header and footer slots
- Clickable card support
- Loading and error states

#### Props
```typescript
interface MetricsChartCardProps {
  title: string;
  value: string | number;
  unit?: string;
  chartData: ChartDataPoint[];
  timePeriod?: TimePeriod;
  onTimePeriodChange?: (period: TimePeriod) => void;
  availablePeriods?: TimePeriod[];
  chartType?: 'bar' | 'line' | 'area';
  variant?: 'default' | 'outlined' | 'elevated';
  loading?: boolean;
  error?: string;
  onClick?: () => void;
}
```

#### Usage Example
```tsx
<MetricsChartCard
  title="Crop Yield"
  value={245}
  unit="kg/ha"
  chartData={[
    { label: '1', value: 180 },
    { label: '2', value: 200 },
    { label: '3', value: 245 },
  ]}
  timePeriod="week"
  onTimePeriodChange={(period) => console.log(period)}
/>
```

#### Use Cases
- Agricultural metrics (yield, rainfall, temperature)
- Business KPIs (revenue, sales, growth rates)
- Energy monitoring (consumption, production)
- Performance tracking (speed, efficiency)
- Environmental data (pollution, weather)
- User analytics (engagement, retention)

#### Documentation
- Main file: `MetricsChartCard.tsx`
- Styles: `MetricsChartCard.styles.ts`
- Stories: `MetricsChartCard.stories.tsx` (15+ stories)
- Types: `types.ts`
- Docs: `demo/frontend/docstrings/244_4131.md`

---

### 4. SearchFilterBar

**Type**: Input / Filter Component
**Figma Node**: 244:4099
**Files**: `SearchFilterBar/`

#### Description
A compound search and filter component that combines a search input field, filter chips, and toggle options in a single horizontal bar.

#### Key Features
- Search input with icon
- Multiple filter chips
- Toggle switches
- Clear search functionality
- Responsive design
- Loading and error states
- Customizable appearance

#### Props
```typescript
interface SearchFilterBarProps {
  searchValue: string;
  onSearchChange: (value: string) => void;
  onSearchClear?: () => void;
  filterChips?: FilterChip[];
  onFilterChipClick?: (chipId: string) => void;
  toggleOptions?: ToggleOption[];
  onToggleChange?: (optionId: string, checked: boolean) => void;
  placeholder?: string;
  loading?: boolean;
  error?: string;
}
```

#### Usage Example
```tsx
<SearchFilterBar
  searchValue={searchTerm}
  onSearchChange={setSearchTerm}
  filterChips={[
    { id: 'active', label: 'Active', selected: true },
    { id: 'pending', label: 'Pending', selected: false },
  ]}
  onFilterChipClick={handleFilterClick}
/>
```

#### Documentation
- Main file: `SearchFilterBar.tsx`
- Styles: `SearchFilterBar.tsx` (inline styled components)
- Stories: `SearchFilterBar.stories.tsx`
- Types: `types.ts`

---

### 5. SvgIcon

**Type**: Media / Icon Component
**Files**: `SvgIcon/`

#### Description
A utility component for rendering SVG icons with consistent sizing and styling.

#### Documentation
- Main file: `SvgIcon.tsx`

---

### 6. Tabs

**Type**: Navigation Component
**Files**: `Tabs/`

#### Description
A basic tabs component for organizing content into separate views.

#### Documentation
- Files in `Tabs/` directory

---

### 7. Typography

**Type**: Text Component
**Files**: `Typography/`

#### Description
Typography utilities and presets for consistent text styling.

#### Documentation
- Files in `Typography/` directory

---

## Component Statistics

### By Type
- **Layout/Container**: 3 (AppHeader, ContentCard, SearchFilterBar)
- **Data Visualization**: 1 (MetricsChartCard)
- **Navigation**: 2 (AppHeader, Tabs)
- **Utilities**: 2 (SvgIcon, Typography)

### By Maturity
- **Production Ready (with full docs)**: 3
  - AppHeader
  - ContentCard
  - MetricsChartCard
- **Stable**: 1
  - SearchFilterBar
- **Utility**: 3
  - SvgIcon
  - Tabs
  - Typography

### Documentation Coverage
- **Complete (Figma node, types, stories, docs)**: 3 components
- **Partial (types, stories)**: 1 component
- **Basic**: 3 components

---

## Design System Integration

### Theme Tokens Used
All components integrate with Material-UI theme:
- `theme.palette.*` - Colors
- `theme.spacing()` - Spacing
- `theme.typography.*` - Typography
- `theme.shadows[]` - Shadows
- `theme.breakpoints.*` - Responsive breakpoints
- `theme.transitions.*` - Animations

### Accessibility Features
- ARIA labels and roles
- Keyboard navigation support
- Screen reader friendly
- Focus indicators
- Semantic HTML

### Responsive Design
- All components are mobile-friendly
- Breakpoint-based adaptations
- Flexible layouts
- Touch-friendly targets

---

## Usage Guidelines

### Installation
Components are already available in the shared component library:

```typescript
import { AppHeader } from '@/shared/components/ui/AppHeader';
import { ContentCard } from '@/shared/components/ui/ContentCard';
import { MetricsChartCard } from '@/shared/components/ui/MetricsChartCard';
import { SearchFilterBar } from '@/shared/components/ui/SearchFilterBar';
```

### Best Practices

#### Do's ✅
- Use semantic component names that reflect structure, not content
- Leverage theme tokens instead of hardcoding colors
- Pass data via props, never hardcode domain-specific values
- Use TypeScript types for prop validation
- Test components with Storybook before integration
- Follow accessibility guidelines (ARIA, keyboard navigation)

#### Don'ts ❌
- Don't bypass theme tokens with inline styles
- Don't hardcode content or domain-specific data
- Don't nest components excessively (affects performance)
- Don't ignore TypeScript errors
- Don't skip loading/error states
- Don't forget responsive design considerations

### Component Selection Guide

**Need a header/navigation bar?**
→ Use `AppHeader`

**Need a container for content?**
→ Use `ContentCard`

**Need to display metrics with charts?**
→ Use `MetricsChartCard`

**Need search with filters?**
→ Use `SearchFilterBar`

**Building something custom?**
→ Compose with `ContentCard` + other primitives

---

## Development Workflow

### Adding New Components
1. Generate from Figma using component generation pipeline
2. Create in `src/shared/components/ui/<ComponentName>/`
3. Follow folder structure:
   ```
   ComponentName/
   ├── ComponentName.tsx
   ├── ComponentName.styles.ts
   ├── ComponentName.stories.tsx
   ├── types.ts
   └── index.ts
   ```
4. Add comprehensive Storybook stories
5. Create JSDoc documentation in `docstrings/`
6. Run linting and fix errors
7. Update this index

### Testing Strategy
- **Unit tests**: Component logic and state
- **Storybook**: Visual testing and documentation
- **Integration tests**: Component interactions
- **Accessibility tests**: ARIA, keyboard navigation

---

## Roadmap

### Planned Components
- Form components (Input, Select, Checkbox, Radio)
- Data tables with sorting/filtering
- Modal/Dialog components
- Toast/Notification system
- Loading indicators
- Breadcrumbs
- Pagination
- File upload

### Planned Enhancements
- Dark mode support for all components
- Animation library integration
- Performance optimizations
- Expanded chart types (line, area, pie)
- Advanced filtering capabilities
- Drag and drop support

---

## Support & Contributing

### Issues
Report component bugs or request features via project issue tracker.

### Contributing
1. Follow existing component patterns
2. Ensure TypeScript types are complete
3. Add Storybook stories for all states
4. Document props and usage
5. Run linting before committing
6. Add to this index

### Component Generation
Use the MCP component generation pipeline:
```bash
/component_generator_mcp:run_component_generation_pipeline <node_id>
```

---

## Version History

- **v1.0.0** (2026-01-20): Initial component library with 8 components
  - AppHeader (244:4922)
  - ContentCard (244:4580)
  - MetricsChartCard (244:4131)
  - SearchFilterBar (244:4099)
  - SvgIcon, Tabs, Typography (utilities)

---

## Additional Resources

### Documentation
- Component-specific docs: `demo/frontend/docstrings/`
- Storybook: Run `npm run storybook`
- Theme configuration: `src/shared/theme/index.ts`

### Related Files
- Best practices: `CLAUDE.md`
- Component generation: `component_generation/`
- MCP servers: Docker containers on ports 7101-7106

---

**Last Updated**: January 20, 2026
**Maintained By**: Development Team + Claude Sonnet 4.5
