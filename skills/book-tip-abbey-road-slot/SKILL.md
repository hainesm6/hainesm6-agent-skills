---
name: book-tip-abbey-road-slot
description: Books a resident's car slot at Abbey Road Reuse and Recycling Centre (the tip, Park Royal, NW10 7TJ) through West London Waste's online booking form in a browser. Use when the user asks to book the tip, a tip run, a recycling centre slot, or a slot at Abbey Road.
---

# Book a tip slot at Abbey Road

Books a resident's slot at **Abbey Road Reuse and Recycling Centre**, Abbey Road, London NW10 7TJ. West London Waste runs the site. Residents can visit from 8am to 4pm on Mondays and Thursdays to Sundays. The last entry is at 3:45pm, and the site is closed to residents on Tuesdays and Wednesdays.

You need a browser you can drive. Use the one the user names. If they don't name one, use whichever is available.

## 1. Gather the details

### Personal details: read them from the user's vault

The user keeps their details in a note called `personal-details.md` in their Obsidian vault. Look for it in this order:

1. **Local file.** On a machine with Google Drive for Desktop, it is at `<Google Drive>/My Drive/phone-sync/The vault/personal-details.md`, usually under `G:\My Drive`.
2. **Google Drive connector.** Search for a file titled `personal-details.md` in the vault folder `phone-sync/The vault`, then read it.

Take these from the note:

- First names: all of them, exactly as written
- Last name
- Email
- Postcode and address
- Registration and vehicle type
- Ownership, for the "hire vehicle" question

If you can't reach the note, or a field is missing, ask the user for what's missing. Then offer to add the answers to the note so the next booking doesn't ask again. If they agree, follow the vault's `CLAUDE.md` when editing it.

Treat these details as private. Enter them only into the booking form.

### What to ask the user

Ask in one round, with every question that is still open:

- **Day and time. Always ask.** Before asking, open the calendar and read the free slots for the days they mention, so the options you offer are real.
- **Items. Ask unless the user has given you a list** or pointed you to one, for example a `DUMP.md` or a note. Ask for counts as well as item types.
- **Vehicle.** Ask only if it differs from the note, for example a hired van. A van needs photo ID and proof of address on arrival. A medium or large van is booked as a separate slot type.

Map each item to the form's waste types before the confirmation step. Common mappings:

| Item | Waste type |
|---|---|
| Laptop | Laptop |
| Keyboard, heater, kettle, other small electricals | Small electrical appliances |
| Monitor, TV | TVs and monitors |
| Paint cans | Paint |
| Batteries | Batteries |
| Cardboard packaging | Paper and cardboard |
| Polystyrene, plastic film | Plastics (other) |
| Freestanding desk, chair, wardrobe | Wooden furniture |

Some types are chargeable: DIY and building waste, garden wood, kitchen and bathroom fittings, and fitted furniture. If any item falls in one, tell the user. The site charges for the whole load when any part of it is chargeable, and the "Are you bringing any DIY waste?" answer has to match.

At Abbey Road, residents can bring either two 50-litre bags of DIY waste a week, or one large bulky item such as a door or bathroom unit, without charge.

## 2. Fill in the form

Start at `https://book.westlondonwaste.gov.uk/brent`. It redirects to `westlondonwaste.hwrc.bookinglab.co.uk`. Read pages as text where you can.

1. **Site.** Click Select on **Abbey Road Reuse and Recycling Centre**. The page lists each site twice, and the first set of buttons may be off-screen. Use the one that is visible.
2. **Resident.** Choose Resident.
3. **Slot type.** Choose "Book a slot for a car / small van / motorcycle". If the user is bringing a medium or large van, choose the van slot type instead.
4. **Calendar.** Pick the date, then the time, then click Next.
5. **Details page.**
   - Enter all the first names from the note in the First name field, then the last name, the email and the email again to verify it.
   - Enter the postcode and click **Find address**. Then choose the exact address from the dropdown. Watch for near matches, such as 20 and 20A.
   - Set the type of vehicle, the hire vehicle answer and the DIY answer. A leased car is not a hire vehicle.
   - After you answer "hire vehicle", a **Vehicle registration** field appears. Type the registration and click **Find vehicle**. The DVLA check fills in the make and colour. Check they match the note.
   - Tick the waste types.
6. **Checkboxes need real clicks.** Setting a checkbox programmatically, for example with a form-fill tool, changes the DOM but not the page's own state. The form then still refuses the boxes, and your ticks don't show on screen. Click each checkbox by its on-screen position, then take a screenshot to confirm the tick shows. This applies to the waste types and to both acceptance boxes.

## 3. Confirm with the user, then book

Before ticking the two acceptance boxes, stop and show the user the full booking:

- Date and time
- Vehicle and registration
- Name, email and address
- Hire and DIY answers
- Every waste type ticked

Ticking those boxes accepts the site's privacy notice and terms on the user's behalf. Clicking Confirm makes the booking. Do both only after the user says yes to that summary. If they change anything, make the change and show the summary again.

After their yes:

1. Click both acceptance boxes and click Next.
2. Check the summary page against what the user approved.
3. Click **Confirm booking** once. The page shows "Loading… Please Wait" for several seconds. Wait and read the page again, and don't click Confirm a second time.
4. The confirmation page gives a reference number and says a confirmation email will follow.

## 4. Report

Give the user:

- The reference number
- The date and slot
- The registration booked
- The waste types booked

Add these reminders:

- Arrive within the slot.
- The load must match the booked waste types.
- Bring the reference, and proof of address in case it is asked for.

If the user's list lives in a project file, such as `DUMP.md`, offer to record the reference and slot there.
