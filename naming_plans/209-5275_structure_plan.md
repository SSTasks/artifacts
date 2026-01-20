# Page Structure Plan

## Page Name
**Name**: ControlPanel
**Justification**: The page serves as a centralized dashboard for system monitoring, management, and control. "ControlPanel" accurately reflects its primary purpose as the main administrative hub providing real-time metrics, alerts, system controls, and user management capabilities. This name is semantic, follows PascalCase convention for React components, and clearly communicates the page's role in the application.

## File Structure
```
src/features/ControlPanel/
├── index.ts                    # Public exports
├── ControlPanelPage.tsx        # Main page component
├── components/                 # Page-specific domain components
│   ├── ControlPanelHeader/    # Domain-specific header component
│   ├── MetricsGrid/           # Grid layout for metrics cards
│   ├── SystemMetricCard/      # Domain-specific metric display
│   └── SystemSearchBar/       # Domain-specific search/filter
├── hooks/                      # Custom hooks
│   ├── useControlPanelData.ts # Hook for fetching dashboard data
│   ├── useMetricsRefresh.ts   # Hook for auto-refresh logic
│   └── useSystemAlerts.ts     # Hook for alert management
├── services/                   # API services
│   ├── metricsService.ts      # Metrics API integration
│   ├── alertsService.ts       # Alerts API integration
│   ├── activityService.ts     # Activity logs API integration
│   └── controlPanelService.ts # Main service orchestrator
├── types/                      # TypeScript types
│   ├── metrics.ts             # Metric-related types
│   ├── alerts.ts              # Alert-related types
│   └── controlPanel.ts        # Page-level types
└── utils/                      # Helper functions
    ├── metricsFormatter.ts    # Format metric values
    └── dateUtils.ts           # Date/time utilities
```

## Main Domain Components
Based on the control panel requirements and component library analysis:

### 1. ControlPanelHeader (Component ID: 244-4922)
**Purpose**: Provides navigation and branding specific to the control panel context

- **Wraps**: `AppHeader` (atomic navigation/layout component)
- **Domain-specific functionality**:
  - Displays "Control Panel" branding
  - Shows current system status indicator
  - Includes admin-specific actions (notifications, settings, system controls)
  - Provides quick access to user profile and logout
- **Key features**:
  - Real-time system status badge in header
  - Alert notifications counter
  - Admin action menu (settings, help, system controls)
  - User info with role display
  - Responsive layout that adapts to mobile

**Props Extension**:
```typescript
interface ControlPanelHeaderProps extends AppHeaderProps {
  systemStatus?: 'healthy' | 'warning' | 'critical';
  alertCount?: number;
  userRole?: string;
  onSystemMenuClick?: () => void;
  onNotificationsClick?: () => void;
}
```

### 2. SystemMetricCard (Component ID: 244-4131)
**Purpose**: Displays system-specific metrics with time-based trends for monitoring infrastructure health

- **Wraps**: `MetricsChartCard` (atomic metrics visualization component)
- **Domain-specific functionality**:
  - Pre-configured for system metrics (CPU, memory, disk, network)
  - Color-coded thresholds (green/yellow/red based on usage levels)
  - Auto-refresh capability for real-time updates
  - Click to drill down into detailed metric views
  - Alert indicators when thresholds are exceeded
- **Key features**:
  - Threshold-based color coding
  - Real-time data refresh (configurable interval)
  - Historical data visualization with trend indicators
  - Tooltip showing detailed metric information
  - Status badges for critical/warning states

**Props Extension**:
```typescript
interface SystemMetricCardProps extends MetricsChartCardProps {
  metricType: 'cpu' | 'memory' | 'disk' | 'network' | 'custom';
  threshold?: { warning: number; critical: number };
  refreshInterval?: number; // in milliseconds
  onDrillDown?: () => void;
  showAlerts?: boolean;
}
```

### 3. MetricsGrid (Component ID: 244-4580)
**Purpose**: Container for organizing multiple metric cards in a responsive grid layout

- **Wraps**: `ContentCard` (atomic container/layout component)
- **Domain-specific functionality**:
  - Responsive grid layout (3 columns desktop, 2 tablet, 1 mobile)
  - Manages loading states for all metrics
  - Handles empty states when no metrics available
  - Supports drag-and-drop reordering (future enhancement)
  - Manages uniform spacing and alignment
- **Key features**:
  - Auto-layout grid with responsive breakpoints
  - Skeleton loaders during data fetch
  - Error boundaries for individual metric failures
  - Uniform card heights and spacing
  - Grid reflow on window resize

**Props Extension**:
```typescript
interface MetricsGridProps {
  children: ReactNode;
  columns?: { desktop: number; tablet: number; mobile: number };
  gap?: string | number;
  loading?: boolean;
  emptyMessage?: string;
}
```

### 4. SystemSearchBar (Component ID: 244-4099)
**Purpose**: Provides search and filtering capabilities specific to control panel data

- **Wraps**: `SearchFilterBar` (atomic search/filter component)
- **Domain-specific functionality**:
  - Search across logs, alerts, and system events
  - Pre-configured filter chips for common queries (Critical, Warning, Info)
  - Toggle for auto-refresh mode
  - Time range selector for historical data
  - Quick filters for resource types (CPU, Memory, Disk, Network)
- **Key features**:
  - Debounced search with minimum character threshold
  - Filter presets for common admin tasks
  - Date range picker integration
  - Save custom filter combinations
  - Clear all filters with one click

**Props Extension**:
```typescript
interface SystemSearchBarProps extends SearchFilterBarProps {
  onTimeRangeChange?: (range: TimeRange) => void;
  autoRefresh?: boolean;
  onAutoRefreshToggle?: (enabled: boolean) => void;
  savedFilters?: SavedFilter[];
  onApplySavedFilter?: (filter: SavedFilter) => void;
}
```

## Component Relationships

The page composition follows this hierarchy:

```
ControlPanelPage
├── ControlPanelHeader (wraps AppHeader)
├── SystemSearchBar (wraps SearchFilterBar)
└── MetricsGrid (wraps ContentCard)
    ├── SystemMetricCard (wraps MetricsChartCard) - CPU
    ├── SystemMetricCard (wraps MetricsChartCard) - Memory
    ├── SystemMetricCard (wraps MetricsChartCard) - Disk
    ├── SystemMetricCard (wraps MetricsChartCard) - Network
    └── [Additional SystemMetricCard components as needed]
```

## Data Flow Architecture

### State Management Pattern
- **Page-level state**: Managed in `ControlPanelPage.tsx` using custom hooks
- **Metric data**: Fetched via `useControlPanelData()` hook
- **Auto-refresh**: Managed by `useMetricsRefresh()` hook with configurable intervals
- **Alerts**: Handled by `useSystemAlerts()` hook with real-time updates

### API Integration
Services in `src/features/ControlPanel/services/`:
- `metricsService.ts` - Fetches real-time and historical metrics
- `alertsService.ts` - Manages system alerts and notifications
- `activityService.ts` - Retrieves activity logs
- `controlPanelService.ts` - Orchestrates all service calls

## Naming Conventions Applied

### Feature Naming
- **PascalCase for feature folders**: `ControlPanel` (reflects page name)
- **Descriptive and semantic**: Name clearly indicates system administration/monitoring

### Component Naming
- **PascalCase for components**: `ControlPanelHeader`, `SystemMetricCard`, `MetricsGrid`, `SystemSearchBar`
- **Domain-specific prefixes**: "System" for infrastructure metrics, "ControlPanel" for page-specific components
- **Descriptive suffixes**: "Card" for card components, "Bar" for search bar, "Grid" for layout containers

### File Naming
- **Component files match component names**: `ControlPanelHeader.tsx`, `SystemMetricCard.tsx`
- **Utility files use camelCase**: `metricsFormatter.ts`, `dateUtils.ts`
- **Service files use camelCase with Service suffix**: `metricsService.ts`, `alertsService.ts`

### Type Naming
- **Type files use camelCase**: `metrics.ts`, `alerts.ts`, `controlPanel.ts`
- **Interface names use PascalCase**: `SystemMetricCardProps`, `MetricsGridProps`
- **Type exports match domain**: Types related to metrics in `metrics.ts`, alerts in `alerts.ts`

### Hook Naming
- **Prefix with "use"**: `useControlPanelData`, `useMetricsRefresh`, `useSystemAlerts`
- **Descriptive of functionality**: Clearly indicates what data/behavior the hook provides

## Implementation Notes

### Atomic Component Reuse
All domain components are **wrappers that extend atomic components** from the shared library:
- Maintain consistent visual design and behavior
- Add domain-specific logic and data handling
- Preserve accessibility and responsive design
- Enable theme integration and customization

### Separation of Concerns
- **Components**: Pure presentation logic
- **Hooks**: State management and side effects
- **Services**: API integration and data fetching
- **Utils**: Pure functions for data transformation

### Testing Strategy
- **Component tests**: Render and interaction testing
- **Hook tests**: State management and side effect testing
- **Service tests**: API integration and error handling
- **Integration tests**: Full page workflow testing

### Performance Considerations
- **Lazy loading**: Components loaded on-demand
- **Memoization**: Use React.memo for expensive renders
- **Debouncing**: Search and filter operations debounced
- **Pagination**: Large data sets paginated
- **Virtual scrolling**: For long lists (activity logs)

### Accessibility (WCAG 2.1 AA)
- Semantic HTML structure
- ARIA labels and roles
- Keyboard navigation support
- Screen reader compatibility
- Sufficient color contrast
- Focus indicators

## Next Steps

1. **Generate Domain Components**: Create each domain component wrapper
2. **Generate Page Service**: Implement state management and API services
3. **Generate Page UI**: Assemble the complete page component
4. **Testing**: Unit and integration tests
5. **Documentation**: Component usage documentation
