# Home

## Systemübersicht

Der Event Service verwaltet Sicherheitsereignisse und bietet folgende Hauptfunktionen:

- Kategorisierung nach Schweregrad (Critical, Warning, Normal) mit näheren Beschreibungenf
- Filterung und Suche in Event-Daten
- Sortierung nach verschiedenen Kriterien
- IP-Adress-Extraktion und -Darstellung

---

# Architecture

## System-Architektur

### Überblick
Der Service folgt einer modernen Frontend-Backend-Architektur:

```
┌─────────────────┐    HTTP/REST    ┌─────────────────┐
│   Frontend      │ ←───────────→   │   Backend       │
│   (Angular)     │                 │   (Django)      │
└─────────────────┘                 └─────────────────┘
         │
         ▼
┌─────────────────┐
│   Event Service │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│   Components    │
│   - All Events  │
│   - Critical    │
└─────────────────┘
```

### Technologie-Stack

**Frontend:**
- Angular & Angular Material Design
- RxJS
- TypeScript
- CSS

**Backend:**
- Django REST Framework
- PostgreSQL
- RESTful API Design

**Kommunikation:**
- HTTP/REST API
- JSON Datenformat

---

## Event-Service


### Klassenbeschreibung

```typescript
@Injectable({
  providedIn: 'root'
})
export class EventService {
  private defaultService = inject(DefaultService);
  private httpClient = inject(HttpClient);
  private updateService = inject(ChartUpdateService);
  
  events: SecurityEvent[] = [];
  loading = false;
}
```

### Hauptverantwortlichkeiten

#### 1. Datenmanagement
- **Laden von Events**: `loadEventsFromBackend()`
- **Caching**: In-Memory-Speicherung der Events
- **State Management**: Loading-States und Error-Handling

#### 2. Datenverarbeitung

**Event-Mapping:**
```typescript
private mapBackendEventsToSecurityEvents(backendEvents: Events[]): SecurityEvent[] {
  return backendEvents.map(backendEvent => ({
    id: backendEvent.id ?? Math.floor(Math.random() * 10000),
    date: this.formatDate(new Date(backendEvent.timestamp)),
    event: this.getDisplayEventType(backendEvent),
    status: this.mapSeverityToStatus(backendEvent.severity),
    ips: this.extractIPs(backendEvent),
    description: this.generateDescription(backendEvent)
  }));
}
```

**IP-Extraktion:**
```typescript
private extractIPs(event: Events): string[] {
  const ips: string[] = [];
  
  // Verschiedene IP-Quellen sammeln
  if (event.source_ips && Array.isArray(event.source_ips)) {
    event.source_ips.forEach(ip => {
      if (ip && typeof ip === 'string' && ip.trim() !== '') {
        ips.push(ip.trim());
      }
    });
  }
  
  // Weitere IP-Felder prüfen...
  return ips;
}
```

#### 3. Beschreibungsgenerierung

Das System generiert automatisch aussagekräftige Beschreibungen basierend auf dem Event-Typ:

```typescript
private generateDescription(event: Events): string {
  const eventType = this.getDisplayEventType(event).toLowerCase();
  
  switch (eventType) {
    case 'network packet':
      const packetInfo = [];
      if (event.protocol) packetInfo.push(`Protocol: ${event.protocol}`);
      if (event.count) packetInfo.push(`Count: ${event.count}`);
      return packetInfo.join(' | ');
      
    case 'login':
      const loginInfo = [];
      if (event.username) loginInfo.push(`User: ${event.username}`);
      if (event.result) loginInfo.push(`Status: ${event.result}`);
      return loginInfo.join(' | ');
      
    // Weitere Event-Typen...
  }
}
```

### Öffentliche API

#### Hauptmethoden

**`getAllEvents(): SecurityEvent[]`**
- Gibt alle geladenen Events zurück
- Verwendung für All-Events-Komponente

**`getCriticalEvents(): SecurityEvent[]`**
- Filtert nur kritische Events
- Verwendung für Critical-Events-Komponente

**`refreshEvents(): Observable<SecurityEvent[]>`**
- Lädt Events neu vom Backend
- Wird bei Chart-Updates ausgelöst

---

# Frontend-Components

## All Events Component

### Übersicht
Die All Events Komponente zeigt eine vollständige Liste aller Sicherheitsereignisse mit erweiterten Filter- und Suchfunktionen.

### Hauptfunktionen

#### 1. Suchfunktion
```typescript
private matchesSearchTerm(event: SecurityEvent): boolean {
  if (!this._searchTerm.trim()) return true;
  
  const search = this._searchTerm.toLowerCase();
  return event.date.toLowerCase().includes(search) ||
         event.event.toLowerCase().includes(search) ||
         event.status.toLowerCase().includes(search) ||
         event.description.toLowerCase().includes(search) ||
         event.ips?.some(ip => ip.toLowerCase().includes(search));
}
```

#### 2. Erweiterte Filterung
```html
<mat-form-field appearance="outline" class="sort-field">
  <mat-label>Sort by</mat-label>
  <mat-select [(ngModel)]="sortBy" (selectionChange)="sortEvents()">
    <mat-option value="">No sorting</mat-option>
    <mat-option value="normal">Normal Events</mat-option>
    <mat-option value="warning">Warning Events</mat-option>
    <mat-option value="critical">Critical Events</mat-option>
    <mat-option value="login">Login Events</mat-option>
    <mat-option value="logout">Logout Events</mat-option>
  </mat-select>
</mat-form-field>
```

#### 3. Sortierung
```typescript
sortEvents() {
  this.filteredEvents.sort((a, b) => {
    let comparison = 0;
    
    // Primäre Sortierung nach Datum
    const dateA = new Date(a.date);
    const dateB = new Date(b.date);
    comparison = dateA.getTime() - dateB.getTime();
    
    // Sekundäre Sortierung nach Event-Typ
    if (comparison === 0) {
      comparison = a.event.toLowerCase().localeCompare(b.event.toLowerCase());
    }
    
    return this.sortDirection === 'desc' ? -comparison : comparison;
  });
}
```

## Critical Events Component

### Übersicht
Die Critical Events Komponente fokussiert sich ausschließlich auf kritische Sicherheitsereignisse.

### Spezialisierung

#### 1. Kritische Events Filter
```typescript
constructor(private eventService: EventService) {
  this.events = this.eventService.getCriticalEvents();
  this.filteredEvents = [...this.events];
}
```

#### 2. Vereinfachte Sortierung
```typescript
sortEvents() {
  const criticalEvents = this.eventService.getCriticalEvents();
  
  if (!this.searchTerm.trim()) {
    this.filteredEvents = [...criticalEvents];
  } else {
    this.filteredEvents = criticalEvents.filter(event => 
      this.matchesSearchTerm(event)
    );
  }
  
  // Spezielle Sortierung für kritische Events
  if (this.sortDirection && this.filteredEvents.length > 0) {
    this.filteredEvents.sort((a, b) => {
      // Priorität: Datum → Event-Typ → Beschreibung
      let comparison = new Date(a.date).getTime() - new Date(b.date).getTime();
      if (comparison === 0) {
        comparison = a.event.toLowerCase().localeCompare(b.event.toLowerCase());
      }
      if (comparison === 0) {
        comparison = a.description.toLowerCase().localeCompare(b.description.toLowerCase());
      }
      return this.sortDirection === 'desc' ? -comparison : comparison;
    });
  }
}
```
---

# API-Integration

## HTTP-Client-Konfiguration

### Base URL Setup
```typescript
export class EventService {
  private apiBaseUrl = 'http://localhost:8000/api';
  
  getUnifiedEvents(): Observable<Events[]> {
    return this.httpClient.get<Events[]>(`${this.apiBaseUrl}/logfiles/unified-event-log/`);
  }
}
```

### Request-Response-Zyklus

#### 1. Request
```typescript
loadEventsFromBackend(): Observable<SecurityEvent[]> {
  this.loading = true;
  
  return this.getUnifiedEvents().pipe(
    map(backendEvents => this.mapBackendEventsToSecurityEvents(backendEvents)),
    tap(mappedEvents => this.events = mappedEvents),
    catchError(this.handleError),
    finalize(() => this.loading = false)
  );
}
```

#### 2. Error Handling
```typescript
private handleError = (error: any): Observable<SecurityEvent[]> => {
  console.error('API Error:', error);
  
  // Fallback-Daten oder leeres Array
  this.events = [];
  
  // Benutzerfreundliche Fehlermeldung
  if (error.status === 404) {
    console.warn('Event endpoint not found');
  } else if (error.status === 500) {
    console.error('Server error occurred');
  }
  
  return of([]);
};
```

### Datenmodell-Mapping

#### Backend-Modell (Events)
```typescript
interface Events {
  id?: number;
  timestamp: string;
  event_type: string;
  severity: string;
  source_ips?: string[];
  src_ip_address?: string;
  dst_ip_address?: string;
  protocol?: string;
  username?: string;
  result?: string;
  incident_type?: string;
  reason?: string;
  details?: any;
}
```

#### Frontend-Modell (SecurityEvent)
```typescript
export interface SecurityEvent {
  id: number;
  date: string;
  event: string;
  status: 'Critical' | 'Warning' | 'Normal';
  ips: string[];
  description: string;
}
```

### Automatische Updates

```typescript
constructor() {
  // Subscription für Chart-Updates
  this.updateSubscription = this.updateService.updateChart$.subscribe(() => {
    this.refreshEvents().subscribe();
  });
}

refreshEvents(): Observable<SecurityEvent[]> {
  return this.loadEventsFromBackend();
}
```

---

# Security

## Sicherheitsmaßnahmen

### Input-Validierung

#### 1. Zeichen-Filterung
```typescript
export class AllEventsComponent {
  private readonly FORBIDDEN_CHARS = /[<>"';[\]{}()\\\/]/g;

  set searchTerm(value: string) {
    this._searchTerm = value ? value.replace(this.FORBIDDEN_CHARS, '').trim() : '';
  }
}
```

#### 2. Keyboard-Event-Filtering
```typescript
onKeyPress(event: KeyboardEvent) {
  const forbiddenChars = '<>"\;[]{}()/';
  if (forbiddenChars.includes(event.key)) {
    event.preventDefault();
    console.log("Blocked forbidden character:", event.key);
  }
}
```

#### 3. Template-Sicherheit
```html
<!-- Automatisches Escaping durch Angular -->
<input matInput 
       [(ngModel)]="searchTerm"
       (keypress)="onKeyPress($event)"
       maxlength="100"
       autocomplete="off"
       spellcheck="false">
```

### XSS-Schutz

#### 1. Template-Escaping
Angular escapt automatisch alle Template-Interpolationen:
```html
<!-- Sicher - automatisches Escaping -->
<td>{{ event.description }}</td>
<td>{{ event.event }}</td>
```

#### 2. Sanitization
```typescript
// Input-Sanitization bei User-Eingaben
private sanitizeInput(input: string): string {
  return input
    .replace(this.FORBIDDEN_CHARS, '')
    .trim()
    .substring(0, 100); // Längen-Begrenzung
}
```
