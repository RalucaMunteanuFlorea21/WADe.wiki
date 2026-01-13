# System Architecture 
Tags: project, infoiasi, wade, web 
- HealthScope follows a service-oriented web architecture. 
## Components 
### Frontend 
- Angular Single Page Application (SPA) 
- Provides search and condition detail views 
- Communicates with backend via REST API 
### Backend 
- NestJS REST API 
- Aggregates and normalizes data from multiple sources 
- Exposes a stable JSON model to the frontend 
### External Data Sources 
- **Wikidata** – structured medical entities and relationships 
- **WikiDoc** – narrative medical descriptions 
- **DBpedia** – encyclopedic abstracts (fallback source)
## Data Flow 
1. User submits a search query 
2. Backend queries Wikidata (SPARQL) 
3. User selects a condition (Q-ID) 
4. Backend aggregates data from Wikidata, WikiDoc, DBpedia 
5. Normalized response is returned to the frontend