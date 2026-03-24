# PITTHU - Gemini Live Happenings Near Route

## Current State
PITTHU is a full-stack travel and logistics app for Uttarakhand. It has booking flow, trip tracking, drone delivery, safety hub, and AI concierge. Google Maps API is integrated. No Gemini integration exists.

## Requested Changes (Diff)

### Add
- `GeminiRouteHappenings` component that calls Google Gemini API (gemini-1.5-flash) with the pickup/drop route context and returns live happenings
- Shows a card/panel with AI-generated insights: road conditions, weather alerts, local events, traffic, landslides, mela/fairs, wildlife crossings, pilgrimage crowds along the route
- Add this component to TripTrackingPage and BookRidePage (after route is selected)
- Gemini API key stored as `VITE_GEMINI_API_KEY` in `.env` (use `AIzaSyB68V2VWxmvhEmZiipTsSDHnTniE_EU4bA` as placeholder, same Google key)
- Loading skeleton while fetching, error state if API fails
- Refresh button to re-fetch latest happenings
- Each happening shown as a chip/card with icon (weather, traffic, event, wildlife, alert)
- Hook: `useGeminiRouteHappenings(from, to)` that calls Gemini API

### Modify
- BookRidePage: after pickup/drop are filled, show GeminiRouteHappenings panel below the booking form
- TripTrackingPage: add a "Live Route Intel" section powered by Gemini above the driver card

### Remove
- Nothing removed

## Implementation Plan
1. Create `src/frontend/src/hooks/useGeminiRouteHappenings.ts` - fetches Gemini API with route prompt
2. Create `src/frontend/src/components/GeminiRouteHappenings.tsx` - UI component showing happenings
3. Update BookRidePage to show GeminiRouteHappenings when from/to are set
4. Update TripTrackingPage to show GeminiRouteHappenings for the active route
5. Add `VITE_GEMINI_API_KEY` to `.env`
