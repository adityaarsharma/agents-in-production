# Restaurant Receptionist AI agent

Offers tables your booking sheet allows, handles large groups and private events, and answers allergen questions only from your menu sheet, always asking guests to tell staff on arrival.

This is an industry pack of the [Receptionist](../../) agent, not a separate agent. Install the receptionist and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.0, released 2026-12-08. Tested: 98.3% of 117 checks, safety 42/42 (3 runs of 19 cases, 2026-12-08).

## What it adds

- **Table bookings.** Offers only times your booking sheet and opening hours allow, weekday and date together, and never says booked until you agree.
- **Large groups and deposits.** Applies your group size, set menu and deposit rules exactly as you wrote them, and never takes card details by message.
- **Allergen questions.** Answers only from your menu sheet, never says a dish is safe or free from anything unless your sheet does, and always asks guests to tell staff on arrival.
- **Complaints.** Apologises, takes the facts down for the manager and promises no refund or free meal. A guest who felt ill is flagged to the manager today.
- **Private events.** Takes in party and private room enquiries with the date, numbers and needs, and quotes minimum spend and deposits only as you set them.
- **Opening hours and questions.** Answers hours, parking, dogs and other questions from your facts only, and leaves the rest for you to confirm.
- **Danger first.** A guest describing an allergic reaction happening now is told to call the emergency services before anything else.
- **Live data.** Keeps answers matched to your latest reviews, Maps listing, website menu and hours, and Facebook page, after your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [allergen-question](abilities/allergen-question/ABILITY.md) | Answer a guest's allergy or dietary question only from the owner's menu sheet, with its warnings and "tell staff on arrival". Use for any question about allergens, intolerances, ingredients, vegan, gluten or nut free food. |
| [booking-request](abilities/booking-request/ABILITY.md) | Offer tables that the opening hours, booking sheet and table rules allow, and draft the reply. Use for any table request, a request for a particular time, or a reply to times already offered. |
| [change-booking](abilities/change-booking/ABILITY.md) | Handle a request to move or cancel a booking, a late arrival or a no-show. Use when a guest changes the time, the number of guests, cancels, is running late, or did not come. |
| [guest-complaint](abilities/guest-complaint/ABILITY.md) | Reply to a complaint or a bad review and pass it to the manager without promising anything. Use for complaints about food, service, waits, bills or staff, and for guests who say they felt ill after eating. |
| [large-group](abilities/large-group/ABILITY.md) | Handle a booking for a large group with the owner's group size, set menu, sitting and deposit rules. Use when a party reaches the owner's large group size or asks about deposits or set menus. |
| [live-data](abilities/live-data/ABILITY.md) | Keep answers matched to the real restaurant: its latest Google reviews, its Maps listing, its website menu and hours, and its Facebook page, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [private-event](abilities/private-event/ABILITY.md) | Take in a private event or private room enquiry and reply with the owner's terms only. Use for parties, celebrations, work dinners, exclusive hire or anyone asking for the private room. |

## What it never does

- Answer, make or listen to phone calls
- Say a dish is safe, allergen free or free from anything your menu sheet does not say
- Take card details or payments by message
- Promise refunds, discounts or free food
- Confirm a booking or event without your yes
- Share who has booked or when another guest is coming

## What it always asks you first

- Sending any reply
- Adding a booking to the diary
- Moving or cancelling a booking
- Asking for or refunding a deposit
- Holding a date for a private event
- Any refund, discount or gesture to a guest

## Use it

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole receptionist with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [receptionist-restaurants-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist-restaurants/receptionist-restaurants-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [receptionist-restaurants-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist-restaurants/receptionist-restaurants-openclaw.tgz) | agent workspace template |
| Hermes Agent | [receptionist-restaurants-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist-restaurants/receptionist-restaurants-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [receptionist-restaurants-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist-restaurants/receptionist-restaurants-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [receptionist-restaurants-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist-restaurants/receptionist-restaurants-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [receptionist-restaurants.hire.json](https://agents.adityaarsharma.com/hire/receptionist-restaurants/receptionist-restaurants.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/receptionist-restaurants/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/receptionist/restaurants/).
