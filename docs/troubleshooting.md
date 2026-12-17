# Troubleshooting

## Conversions not showing in Google Ads
- Check the conversion action is set to Primary and included in the Conversions column.
- Use GTM Preview to confirm the Google Ads conversion tag fires on the event.
- Allow up to 24 hours (longer for imported GA4 conversions) before judging.

## GA4 events missing
- Open GA4 DebugView with GTM Preview running and confirm the event name matches your spec exactly.
- Check that consent mode is not blocking analytics_storage in your test.

## Meta events counted twice
- Pixel and CAPI events must share the same event_name and event_id.
- In Events Manager, check the deduplication column for each event.

## Form submissions not tracked
- Many forms submit with JavaScript. Push a dataLayer event on success instead of relying on the Form Submission trigger.
