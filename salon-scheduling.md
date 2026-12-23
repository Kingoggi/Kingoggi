[← Sunday AI portfolio](README.md)

# Keeping a salon booking when a move fails

A client calls to move an 11:30 appointment to 10:30. The stylist has an opening, but another stylist is using the only suitable chair until 10:45. The receptionist needs to offer a different time without losing the client’s original booking.

![The requested 10:30 to 11:00 slot overlaps the first booking by 15 minutes. The alternative starts at 10:45 and ends at 11:15.](salon-chair.png)

## What the receptionist can offer

| Request | Chair availability | What happens to the original 11:30 booking? |
| --- | --- | --- |
| Move to 10:30 | Occupied until 10:45 | The request fails. The client keeps 11:30. |
| Move to 10:45 | Free for the full 30 minutes | Once the move succeeds, 11:30 is available again. |
| Cancel the original appointment | No replacement needed | The slot opens up and the cancellation stays in the appointment history. |

These are separate choices from the same starting point. The example assumes the stylist is available, the salon is open and no cleanup time is needed between clients.

## How I built the scheduling logic

I broke services into timed phases. Each phase can reserve staff and equipment for the part of the service that needs them. The availability check uses opening hours and existing reservations to find possible starts.

A time can become unavailable between a search and the moment someone confirms it. I check the requested time again when saving. The change to the appointment and its reservations succeeds or fails together. If a move fails, the original time and reservations stay in place.

## What I test

- **Partial overlap.** A request that shares even part of a reserved interval must fail without leaving a partial booking.
- **Failed move.** After a conflict, the original appointment must remain unchanged and a second attempt at a free time must still work.
- **Successful move.** The appointment keeps its identity, all phases shift together and the old slot becomes bookable again.
- **Cancellation.** Active reservations are released while the appointment history remains available.

This is a prototype. The diagram and appointment times are illustrative. No customer data, application code or production results are included.
