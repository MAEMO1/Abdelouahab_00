# CONTENT_MODEL.md — Canonical Content Types

These content types must be the single source of truth in this repo.

## 1) Tour
Purpose: reusable tour template (works for group trips, private tours, and example itineraries).

Required fields:
- id (slug)
- title
- summary
- heroMedia (image/video)
- highlights (3–6 bullets)
- durationDays (number)
- durationNights (optional)
- routeHighlights (list of locations)
- travelStyle (private | small_group | custom)
- priceFrom (optional; for inquiry-first)
- itineraryDays[]:
  - dayNumber
  - title
  - description
  - media (optional)
- inclusions[] (bullets)
- exclusions[] (bullets)
- faqs[] (Q/A)
- testimonials[] (references)
- seo:
  - title
  - description
  - canonical
  - ogImage

## 2) Departure
Purpose: date-bound instance of a Tour (for group departures).

Fields:
- tourId (ref)
- startDate
- endDate
- status (available | limited | sold_out | waitlist)
- minParticipants (optional)
- maxParticipants (optional)
- price (optional; override priceFrom)
- notes (optional)

## 3) Testimonial
Fields:
- quote
- name (or initials)
- context (e.g., “family trip 2023”)
- year
- rating (optional)
- photo (optional)

## 4) Page
Fields:
- slug
- title
- sections[] (blocks)
- seo

## 5) Section blocks (shared)
- Hero
- TrustStrip
- FeatureGrid
- TourCardList
- ItineraryTimeline
- FAQAccordion
- TestimonialsCarousel
- CTA (button + optional WhatsApp)
- RichText
