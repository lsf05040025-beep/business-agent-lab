# PRD: Daily Outfit Assistant

## Purpose and success
Help one user decide how warmly to dress during seasonal transitions in Sejong City, South Korea. The user often feels cold when leaving home but too hot later, feels hot more easily than average, and prefers adjustable layers. The first version succeeds if the user rates recommendations useful on **at least 6 of 10 workdays** during a trial. Usefulness is recorded separately from comfort feedback.

## User and daily experience
- Location: Sejong City; timezone: `Asia/Seoul`; temperatures in °C.
- Schedule: send at **8:50 AM, Monday–Friday**, including public holidays; no weekend messages.
- Routine: morning commute starts at 9:00 AM, arriving indoors around 9:30 AM; evening commute starts at 6:00 PM. Each includes about 15 minutes of walking outdoors.
- Style: slightly formal (smart casual), without requiring a suit or dress shirt. Recommend general clothing types rather than owned wardrobe items.
- Delivery: a notification in regular personal WeChat, through a third-party Official Account notification service. The user accepts tapping to read the full recommendation and submit feedback.
- Language: Chinese and English in each recommendation, with equivalent advice in both languages.

## MVP requirements
| Capability | Required behavior |
| --- | --- |
| Weather | Retrieve a recent hourly forecast for Sejong before sending. Use the morning and evening commute windows, including temperature, apparent (“feels like”) temperature, precipitation probability/type, and wind. Show the forecast update time. |
| Outfit | Suggest a top, removable outer layer(s), bottoms, and shoes appropriate for walking and smart casual workwear. Start with a lighter warmth preference because the user runs hot. |
| Layering | Explain which layers to wear for each commute and what to remove indoors. Prioritize commute conditions rather than midday outdoor weather; avoid relying only on the daily high/low. |
| Conditions | Add actionable rain, snow, and wind guidance when relevant, such as an umbrella, waterproof shoes, or a windproof layer. |
| Message | Include both commute forecasts, the outfit, a brief explanation of warmth, and layer adjustments in Chinese and English. Provide a link to feedback. |
| Feedback | Let the user select too hot, comfortable, or too cold and identify morning commute, evening commute, or indoors. Link feedback to its recommendation and date. Also ask whether that day's advice was useful. |
| Personalization | Persist comfort preferences and adjust future warmth recommendations gradually. Morning/evening feedback informs the relevant commute; indoor feedback informs base layers and removability. Acknowledge saved feedback. Missing feedback does not imply comfort or usefulness. |
| Scheduling | Trigger delivery at 8:50 AM local time Monday–Friday and avoid duplicate daily recommendations. Record delivery status; distinguish provider acceptance from confirmed arrival where available. |
| Failure handling | Retry transient forecast/delivery failures within a bounded period. If a current forecast remains unavailable, issue an honest availability notice rather than invent weather or reuse an old forecast as current. Record failures for troubleshooting. |

## Scope and delivery constraints
**Included:** one user, fixed city and routine, scheduled recommendations, bilingual content, feedback, and persistent personalization. **Excluded:** wardrobe uploads, shopping links, outfit images, location tracking, multiple users/cities, holiday calendars, midday alerts, and unrestricted conversational chat.

Target **zero recurring cost**, including weather, hosting, notifications, and feedback storage. Prefer rules and fixed bilingual wording to avoid paid AI. No paid dependency is authorized; free tiers must still meet delivery requirements.

WeChat setup starts from scratch. Validate account eligibility, access in South Korea, full-message viewing, linked feedback, and delivery timing before selecting a provider. Direct chat replies are not required. If no free route supports the agreed flow, revisit cost or delivery with the user.

Candidates checked October 7, 2026: [Server酱](https://sct.ftqq.com/docs/getting-started/channels/) offers five free sends/day; [PushPlus](https://pushplus.plus/doc/channel/) lists free WeChat delivery. Forecast, hosting, and storage providers remain implementation decisions.

## Validation and acceptance
Verify weekday scheduling at 08:50 in `Asia/Seoul`, weekend suppression, duplicate prevention, bilingual equivalence, contrasting morning/evening temperatures, precipitation/wind guidance, lighter initial preferences, context-specific feedback updates, and forecast/delivery failures. Run an end-to-end test with the user's notification channel before starting the trial. Record useful-day ratings across 10 workdays; days without a usefulness rating do not count toward the six required useful days. Delivery failures remain visible in the trial record.
