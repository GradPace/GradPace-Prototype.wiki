# Interface: Local Events

**Authors**: Dawson, Steve

The page that lists recommended Hampton Roads networking events and shows which skills each event covers.

> **Note:** The recommendation and question features described here are built and working in the prototype's backend. The Local Events page itself has not been built yet, so there are no screenshots. This page describes what the student will see and how it behaves, and it will be updated with screenshots when the page is added. All events in the prototype are **fictional** sample data, so please don't try to attend them.

## What this page is for

GradPace compares your skills with what employers expect for your target role and finds the gaps. Local Events uses those gaps to suggest a networking event near you that is worth your time. It answers three questions: *Which event should I go to, why this one, and what exactly will it be like?*

## What you see

The page shows **one recommended event** at a time, chosen for you, with a short written reason.

| Part | What it shows |
|---|---|
| **The reason** | One or two sentences, written by GP<sup>AI</sup>, on why this event suits you (for example, that it covers a skill gap like SQL). |
| **Event details** | Title, date, time, how long it lasts, city, venue, cost, format (in person or online), what it focuses on, who it is for, prerequisites, how to register, speakers, a description, an agenda, and the key topics. Anything that doesn't apply is shown as "TBA". |
| **Distance** | How many miles the event is from the location on your profile. |
| **Questions left** | How many of your 3 questions about this event you have not used yet (see [Asking about an event](#asking-about-an-event)). |

## How the event is chosen

GradPace looks at every upcoming event in the Hampton Roads area and gives each one a score out of three things:

| Factor | Weight | How it works |
|---|---|---|
| **Your skill gaps** | 50% | How much of your biggest skill gaps (for your target role) the event's focus and topics cover. |
| **How soon it is** | 25% | Events happening soon score higher. An event 90 or more days away scores zero on this part. |
| **How close it is** | 25% | Events near your profile location score higher. An event 60 or more miles away scores zero on this part. |

The three best-scoring events are handed to GP<sup>AI</sup>, which **picks one and explains why**. The AI can only choose from those three, so it can't make up an event. If the AI is unavailable, the page shows a standard reason built from the same ranking instead of leaving the space empty.

Your recommendation is saved for 10 minutes so the page loads quickly when you come back to it.

### Your location

Distance comes from the location on your profile. Choose it from the suggestions that appear as you type it in [Student Profile](Student-Profile) setup (for example, *Norfolk, VA*), so GradPace can find it exactly. The distance is in a straight line, not driving distance. If your location can't be recognized, no distance is shown and distance counts as neutral in the ranking, so you still get a recommendation.

### Which events are included

- Only events in **Hampton Roads**: Norfolk, Virginia Beach, Chesapeake, Portsmouth, Suffolk, Hampton, Newport News, Williamsburg, Yorktown, Smithfield, Gloucester and Franklin.
- Only events that **haven't happened yet**. Past events drop off automatically.
- The prototype has 12 sample events in this area, running from late November 2026 to early February 2027.

## Asking about an event

You can ask questions about the recommended event, such as *"What will I learn?"* or *"Why is this one right for me?"*

**You get 3 questions per event.** The limit is set for the prototype and cannot be raised.

| If you ask... | What happens | Counts toward your 3? |
|---|---|---|
| A plain fact: *when, where, how much, how long, who is speaking, how do I register, what do I need to know first, is it in person* | Answered **instantly from the event details**, without the AI. | No. These still work after you have used all 3. |
| Something open-ended: *what will I learn, why this one, is it good for me* | GP<sup>AI</sup> answers, using only the event details. | **Yes** |
| Something the event details don't say | You see: *"That isn't in the event details, so I can't say."* | No |
| Something unrelated to the event | You see: *"I can only answer questions about this event."* | Yes |
| A question after you've used all 3 | You see: *"You have used all 3 questions for this event."* | n/a |
| A question while the AI is unavailable | You see: *"The AI model is unavailable right now. Please try again shortly."* | No |

Questions can be up to 300 characters, and answers are plain text of up to 700 characters.

> **Good to know:** GP<sup>AI</sup> is a small language model that runs on GradPace's own server, so its answers can be imperfect. For anything important, such as the date, cost or how to register, rely on the event details shown on the page.

## Prototype compared with the product specification

Section 3 of the product specification describes a fuller version of this feature. This table shows where the prototype is simpler.

| Specification | In the prototype |
|---|---|
| **3.1.1.2.3** The event feed lists recommended events in descending order of relevance, each with a relevance score. | One recommended event is shown, with a written reason. A numeric score is used internally to rank events but isn't shown. |
| **3.1.2.5-04** Recommend up to 10 events. | One event. |
| **3.1.2.5-12, 3.1.2.5** Events are limited to Norfolk, Virginia. | Events are limited to the Hampton Roads area, as in design constraint DC-3.3-13. |
| **3.1.2.5-06 to -09** GP<sup>AI</sup> reads each event once and stores the skills it covers. | The sample events list their focus and key topics in the data. GP<sup>AI</sup> is used to pick among the top three events, write the reason, and answer questions. |
| **3.1.2.5-03** Only events with a relevance score above 0 are recommended. | Every upcoming event is ranked, including ones that don't match a skill gap, so you still get a suggestion based on how soon and how close it is. |
| **3.1.2.5-11** Events are re-ranked when your skill gaps change. | Events are ranked each time your recommendation is calculated, and the result is kept for 10 minutes. |
| **FR-3.1.1.2.3-03** A message says no events match when none qualify. | A message says *"No upcoming Hampton Roads events."* only when there are no upcoming events at all. |
| *(not in the specification)* | Asking up to 3 questions about the recommended event. |

## Troubleshooting

| Problem | What to do |
|---|---|
| *"No student profile yet."* | Finish setting up your [Student Profile](Student-Profile) first. Recommendations are based on it. |
| *"No upcoming Hampton Roads events."* | All sample events in the area have already passed. |
| The distance is missing. | Pick your location from the suggestions in your profile so GradPace can find it. |
| The reason sounds generic. | The AI was unavailable, so GradPace used a standard reason built from the same ranking. Try again in a few minutes. |
| I can't ask any more questions. | You have used your 3 questions for this event. Plain fact questions (date, place, cost and so on) still work. |

## Behind the scenes

For anyone working on the prototype, the page is backed by these endpoints. All of them require you to be logged in.

| Endpoint | What it does |
|---|---|
| `GET /api/intelligence/events/` | Upcoming Hampton Roads events, soonest first. |
| `GET /api/intelligence/events/recommendation/` | The recommended event, the reason, whether the reason came from the AI or the standard template, the distance, and how many questions are left. |
| `GET` / `POST /api/intelligence/events/<id>/chat/` | Your past questions and answers for an event, and asking a new one. |
| `GET /api/intelligence/places/?q=` | Location suggestions for the profile form. |

The AI answers using only the event's own details. Each question is cleaned before it is sent, the AI must name which event detail its answer comes from, and an answer that doesn't match that detail is replaced with *"That isn't in the event details, so I can't say."*
