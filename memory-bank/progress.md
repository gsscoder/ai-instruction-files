# Project Progress

## Status
- Initial scaffold complete. Full repo structure created, dependencies declared, FastAPI app wired with server-rendered templates and one working HTMX route
- Implemented Bitcoin pane

## Curent Focus
- Implement Securities pane

## Recent Changes
- Project scaffolding, UI integration, and access control; FastAPI app structured with HTMX (vendored 2.0.4) and Jinja2, displays live EUR pricing in the asset header, and restricts access to localhost via middleware returning 403 for non-loopback requests
- Bitcoin Stats tab enhancements and data source migration; introduces RETURN metric computed as actual value minus total invested with conditional styling, and replaces yfinance with Peach Bitcoin API (BTCEUR via httpx) while preserving the get_price_eur() interface