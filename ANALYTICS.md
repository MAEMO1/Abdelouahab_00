# ANALYTICS.md — Event Taxonomy

## 1) Principles
- Track intent, not vanity.
- Respect consent (no non-essential scripts before opt-in).
- Events must be consistent across pages.

## 2) Core events
### Discovery
- view_tour_list
- view_tour_detail
- filter_tours (with filter keys)
- click_related_tour

### Conversion
- start_inquiry_form (tourId optional)
- submit_inquiry_form (tourId optional; leadType: tour|custom|contact)
- click_whatsapp (page, tourId optional)
- click_email (page)
- click_call (page)

### Trust (optional)
- expand_faq
- view_testimonials

## 3) Required properties
- page_type (home | tour_list | tour_detail | about | contact | policy)
- tourId (optional)
- leadType (optional)

## 4) Reporting (minimum)
- Sessions → Tour detail views → Inquiries
- Inquiries by leadType and by tourId
- WhatsApp click-through by page type
