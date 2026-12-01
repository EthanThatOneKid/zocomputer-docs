
/openapi.json get /models/catalog
Return the full public model catalog — the picker model list plus the scalar globals (default chat model, featured flags/labels, image provider models, deprecation map). The web app and the marketing site read it. Public (no auth); host-specific disabled models are filtered separately at request time. Cached for 1 minute.
