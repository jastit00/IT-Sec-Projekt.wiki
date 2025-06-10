# ChartVisibilityService

Dieser Service verwaltet die Sichtbarkeit von Charts mit Preset-Unterstützung, Drag-and-Drop-Funktionalität und dynamischer Größenanpassung.

## Überblick

Der `ChartVisibilityService` verwaltet Chart-Sichtbarkeitszustände über verschiedene Presets hinweg, erzwingt maximale Sichtbarkeitslimits und speichert Konfigurationen im localStorage.

## Hauptfunktionen

- **Maximale sichtbare Charts**: Beschränkung auf 4 sichtbare Charts gleichzeitig
- **Preset-Unterstützung**: Mehrere Chart-Konfigurationen pro Preset-ID
- **Persistente Speicherung**: Chart-Zustände werden im localStorage gespeichert
- **Echtzeitaktualisierungen**: Sofortige Updates über Observables

### Chart Interface
```typescript
interface Chart {
  id: string;
  name: string;
  visible: boolean;
}
```

## Drag-and-Drop Verhalten

Der Service unterstützt Drag-and-Drop durch das Chart-Management-System:

- **Chart-Neuanordnung**: Charts können innerhalb des Dashboards neu angeordnet werden
- **Sichtbarkeitsbeschränkungen**: 4-Chart-Limit wird bei Drag-Operationen eingehalten
- **Zustandsspeicherung**: Chart-Positionen werden automatisch nach Drag-Operationen gespeichert

### Drag-Implementation
```typescript
// Nach Drag-Operation
onChartDrop(chartId: string, newPosition: number) {
  this.chartVisibilityService.updateChartPosition(chartId, newPosition);
}
```

## Chart-Größenanpassung

### Responsive Verhalten
- **Grid-basiertes Layout**: Charts passen sich basierend auf der Anzahl sichtbarer Charts an
- **Dynamische Größenanpassung**: Automatische Größenanpassung bei Sichtbarkeitsänderungen

### Resize-Integration
```typescript
getChartGridClass(): string {
  const visibleCount = this.chartVisibilityService.getVisibleChartsCount();
  return `chart-grid-${visibleCount}`;
}
```
## API-Referenz

### Wichtige Methoden

#### `toggleChartVisibility(id: string): boolean`
Schaltet Chart-Sichtbarkeit um mit automatischer Limitkontrolle.

```typescript
const success = chartVisibilityService.toggleChartVisibility('chart1');
if (!success) {
  console.log('Maximale Anzahl Charts erreicht');
}
```

#### `addChart(chart: Chart): boolean`
Fügt Chart hinzu oder aktualisiert existierenden Chart.

```typescript
const newChart: Chart = {
  id: 'chart9',
  name: 'Neuer Chart',
  visible: false
};
chartVisibilityService.addChart(newChart);
```

#### `getVisibleCharts(): string[]`
Gibt Array der sichtbaren Chart-IDs zurück.

```typescript
const visibleCharts = chartVisibilityService.getVisibleCharts();
```

## Integration Beispiel
### Drag-and-Drop mit Angular CDK
```typescript
import { CdkDragDrop, moveItemInArray } from '@angular/cdk/drag-drop';

onChartDrop(event: CdkDragDrop<Chart[]>) {
  const charts = this.chartVisibilityService.getAllCharts();
  moveItemInArray(charts, event.previousIndex, event.currentIndex);
  
  // Service mit neuer Reihenfolge aktualisieren
  charts.forEach((chart, index) => {
    this.chartVisibilityService.addChart({
      ...chart,
      order: index
    });
  });
}
```

## Konfiguration

### Standard Charts
```typescript
private defaultCharts: Chart[] = [
  { id: 'chart1', name: 'Attempted Logins', visible: true },
  { id: 'chart2', name: 'Failed Logins', visible: true },
  { id: 'chart3', name: 'Forwarded Packets', visible: true },
  { id: 'chart4', name: 'Incidents', visible: true },
  { id: 'chart5', name: 'DOS Packets', visible: false },
  // ... weitere Charts
];
```

### Service-Konfiguration
```typescript
private readonly MAX_VISIBLE_CHARTS = 4;
```
## Abhängigkeiten

- `@angular/core` - Injectable Service
- `rxjs` - Observable Pattern
- `PresetIdService` - Preset-Verwaltung
- Browser localStorage API