# REST API (OpenAPI) 
Tags: project, infoiasi, wade, web 
- HealthScope exposes a REST API documented using OpenAPI 3.0. 
## Specification 
- File: `docs/openapi.yaml` 
## Main Endpoints 
### Search conditions 
GET `/api/conditions/search?q=term` 
Returns a list of matching medical conditions identified by Wikidata Q-IDs. 
### Condition details 
GET `/api/conditions/{id}` 
Returns aggregated condition data including: 
- Overview 
- Symptoms 
- Risk factors 
- Prevention 
- Source attribution 
### Geographic context 
GET `/api/conditions/{id}/geo?country=RO` 
Returns a simplified geographic risk/context proxy. 
## Examples All endpoints include request/response examples in the OpenAPI file.