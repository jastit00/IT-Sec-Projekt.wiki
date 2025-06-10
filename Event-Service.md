# Home

Willkommen im Wiki des Event Management Systems! Diese Dokumentation bietet eine umfassende Übersicht über die Architektur, Komponenten und Implementierungsdetails unseres Angular-basierten Sicherheitsevent-Verwaltungssystems.

## Schnellstart

- [[Architektur-Übersicht](https://claude.ai/chat/Architecture)](Architecture)
- [[Event Service](https://claude.ai/chat/Event-Service)](Event-Service)
- [[Frontend Komponenten](https://claude.ai/chat/Frontend-Components)](Frontend-Components)
- [[API Integration](https://claude.ai/chat/API-Integration)](API-Integration)
- [[Sicherheit](https://claude.ai/chat/Security)](Security)
- [[Deployment](https://claude.ai/chat/Deployment)](Deployment)

## Systemübersicht

Das Event Management System verwaltet Sicherheitsereignisse in Echtzeit und bietet folgende Hauptfunktionen:

- **Echtzeitüberwachung** von Sicherheitsereignissen
- **Kategorisierung** nach Schweregrad (Critical, Warning, Normal)
- **Filterung und Suche** in Event-Daten
- **Sortierung** nach verschiedenen Kriterien
- **IP-Adress-Extraktion** und -Darstellung

---

# Architecture

## System-Architektur

### Überblick
Das Event Management System folgt einer modernen Frontend-Backend-Architektur mit klarer Trennung von Präsentations- und Geschäftslogik.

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
- Angular 17+ (Standalone Components)
- Angular Material Design
- RxJS für Reactive Programming
- TypeScript für Type Safety

**Backend:**
- Django REST Framework
- PostgreSQL/MySQL (Datenbankschicht)
- RESTful API Design

**Kommunikation:**
- HTTP/REST API
- JSON Datenformat
- Observable Pattern für Echtzeitdaten

### Komponentenstruktur

```
src/
├── app/
│   ├── services/
│   │   ├── event-service.ts
│   │   └── chart-update.service.ts
│   ├── components/
│   │   ├── all-events/
│   │   └── critical-events/
│   └── models/
│       └── events.model.ts
```

---

# Event-Service

## EventService - Zentrale Geschäftslogik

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

### Reactive Programming

```typescript
constructor() {
  // Initiales Laden der Events
  this.eventSubscription = this.loadEventsFromBackend().subscribe();
  
  // Automatische Updates bei Chart-Änderungen
  this.updateSubscription = this.updateService.updateChart$.subscribe(() => {
    this.refreshEvents();
  });
}
```

### Error Handling

```typescript
loadEventsFromBackend(): Observable<SecurityEvent[]> {
  this.loading = true;
  
  return this.getUnifiedEvents().pipe(
    map(backendEvents => this.mapBackendEventsToSecurityEvents(backendEvents)),
    tap(mappedEvents => this.events = mappedEvents),
    catchError(error => {
      console.error('Error loading events:', error);
      this.events = [];
      return of([]);
    }),
    finalize(() => this.loading = false)
  );
}
```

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

### Template-Struktur

```html
<div class="events-container">
  <div class="controls">
    <!-- Suchfeld -->
    <mat-form-field appearance="outline" class="search-field">
      <mat-label>Search events...</mat-label>
      <input matInput [(ngModel)]="searchTerm" (input)="filterEvents()">
    </mat-form-field>
    
    <!-- Filter-Optionen -->
    <mat-form-field appearance="outline" class="sort-field">
      <mat-select [(ngModel)]="sortBy">
        <!-- Optionen... -->
      </mat-select>
    </mat-form-field>
  </div>
  
  <!-- Event-Tabelle -->
  <table class="events-table">
    <thead>
      <tr>
        <th>Date</th>
        <th>Event</th>
        <th>Status</th>
        <th>IPs</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      @for (event of filteredEvents; track event.id) {
        <tr>
          <td>{{ event.date }}</td>
          <td>{{ event.event }}</td>
          <td><span class="status {{ event.status }}">{{ event.status }}</span></td>
          <td>
            @for(ip of event.ips; track ip) {
              <span class="ip-badge">{{ ip }}</span>
            }
          </td>
          <td>{{ event.description }}</td>
        </tr>
      }
    </tbody>
  </table>
</div>
```

## Critical Events Component

### Übersicht
Die Critical Events Komponente fokussiert sich ausschließlich auf kritische Sicherheitsereignisse und bietet eine vereinfachte, aber fokussierte Benutzeroberfläche.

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

### Template-Unterschiede
```html
<!-- Vereinfachte Kontrollen - nur Suche und Sortierrichtung -->
<div class="controls">
  <mat-form-field appearance="outline" class="search-field">
    <input matInput [(ngModel)]="searchTerm" (input)="filterEvents()">
  </mat-form-field>
  
  <mat-form-field appearance="outline" class="sort-direction-field">
    <mat-select [(ngModel)]="sortDirection" (selectionChange)="sortEvents()">
      <mat-option value="asc">Ascending</mat-option>
      <mat-option value="desc">Descending</mat-option>
    </mat-select>
  </mat-form-field>
</div>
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

### API-Sicherheit

#### 1. HTTPS-Enforcement
```typescript
// Produktionsumgebung
private apiBaseUrl = 'https://api.example.com/api';

// Entwicklungsumgebung
private apiBaseUrl = 'http://localhost:8000/api';
```

#### 2. Request-Validation
```typescript
getUnifiedEvents(): Observable<Events[]> {
  const headers = new HttpHeaders({
    'Content-Type': 'application/json',
    'X-Requested-With': 'XMLHttpRequest'
  });
  
  return this.httpClient.get<Events[]>(
    `${this.apiBaseUrl}/logfiles/unified-event-log/`,
    { headers }
  );
}
```

### Datenschutz

#### 1. IP-Adress-Handling
```typescript
private extractIPs(event: Events): string[] {
  const ips: string[] = [];
  
  // Validierung der IP-Adressen
  const ipRegex = /^(?:[0-9]{1,3}\.){3}[0-9]{1,3}$/;
  
  if (event.src_ip_address && ipRegex.test(event.src_ip_address)) {
    ips.push(event.src_ip_address);
  }
  
  return ips;
}
```

#### 2. Sensitive Data Filtering
```typescript
private generateDescription(event: Events): string {
  // Entfernung sensitiver Daten aus Beschreibungen
  const description = this.buildDescription(event);
  
  // Passwort-Patterns entfernen
  return description.replace(/password[:\s]*[^\s]+/gi, 'password: [REDACTED]');
}
```

---

# Deployment

## Entwicklungsumgebung

### Voraussetzungen
```bash
# Node.js und npm
node --version  # >= 18.x
npm --version   # >= 9.x

# Angular CLI
npm install -g @angular/cli
```

### Installation
```bash
# Repository klonen
git clone [repository-url]
cd event-management-system

# Dependencies installieren
npm install

# Entwicklungsserver starten
ng serve
```

### Entwicklungsserver
```bash
# Standard-Entwicklungsserver
ng serve

# Mit spezifischer Konfiguration
ng serve --host 0.0.0.0 --port 4200

# Mit Live-Reload
ng serve --live-reload
```

## Produktionsumgebung

### Build-Prozess
```bash
# Produktion-Build
ng build --configuration production

# Build-Optimierungen
ng build --prod --aot --build-optimizer
```

### Umgebungskonfiguration

#### environment.ts (Development)
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8000/api',
  enableLogging: true
};
```

#### environment.prod.ts (Production)
```typescript
export const environment = {
  production: true,
  apiUrl: 'https://api.production.com/api',
  enableLogging: false
};
```

### Docker-Deployment

#### Dockerfile
```dockerfile
# Multi-stage build
FROM node:18-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN ng build --prod

FROM nginx:alpine
COPY --from=builder /app/dist/* /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### docker-compose.yml
```yaml
version: '3.8'
services:
  frontend:
    build: .
    ports:
      - "80:80"
    environment:
      - API_URL=http://backend:8000/api
    depends_on:
      - backend

  backend:
    image: backend:latest
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/events
```

### Nginx-Konfiguration
```nginx
server {
    listen 80;
    server_name localhost;
    
    root /usr/share/nginx/html;
    index index.html;
    
    # Angular-Routing
    location / {
        try_files $uri $uri/ /index.html;
    }
    
    # API-Proxy
    location /api/ {
        proxy_pass http://backend:8000/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    # Gzip-Kompression
    gzip on;
    gzip_types text/css application/javascript application/json;
}
```

## Monitoring & Logging

### Application Monitoring
```typescript
// Error-Reporting Service
@Injectable()
export class ErrorReportingService {
  reportError(error: any, context?: string) {
    if (environment.production) {
      // Send to monitoring service
      console.error('Production Error:', error, context);
    } else {
      console.error('Development Error:', error, context);
    }
  }
}
```

### Performance Monitoring
```typescript
// Performance-Metriken
@Injectable()
export class PerformanceService {
  measureApiCall<T>(operation: Observable<T>, operationName: string): Observable<T> {
    const startTime = performance.now();
    
    return operation.pipe(
      tap(() => {
        const duration = performance.now() - startTime;
        console.log(`${operationName} took ${duration.toFixed(2)}ms`);
      })
    );
  }
}
```

### Health Checks
```typescript
@Injectable()
export class HealthCheckService {
  checkApiHealth(): Observable<boolean> {
    return this.httpClient.get(`${this.apiUrl}/health`).pipe(
      map(() => true),
      catchError(() => of(false))
    );
  }
}
```