![Sunday AI · AI tools for small businesses](sunday-ai.png)

I founded Sunday AI in Germany. My background is in automotive mechatronics. Today I build software for small business owners, starting with decisions they make on the shop floor, on the road and at the booking desk.

## ShopOS · Retail pilot

**Can I trust the margin on this product?** A self-service shop operator needs to decide which items deserve a slot in a vending machine. Sales alone can be misleading when purchase prices are missing.

![ShopOS catalogue with seven test products and no purchase prices](catalogue.jpg)

In this test catalogue, all seven products lack a purchase price. ShopOS marks the margin as unknown. The setup panel takes the operator back to the catalogue to enter the missing costs.

![ShopOS asks the operator to enter purchase prices and links back to the catalogue](next-step.jpg)

## Field service · Mobile work orders

**Which job needs attention first?** I built a bilingual app for an electrical contractor. A technician can move between a list of open jobs and a daily schedule in Dutch or German.

| Work orders | Daily schedule |
| --- | --- |
| ![Four fictional jobs with an urgent switchboard fault at the top](work-orders.jpg) | ![Three scheduled visits across two demo teams](day-plan.jpg) |

The urgent switchboard fault at Workshop 01 appears first in the list. Team 1 has the 08:00 visit. Team 2 handles a lighting installation at 10:30, leaving Team 1 to fit a charging point at 14:00.

## Salon scheduling · Prototype

**A stylist is free at 10:30. Is the chair free too?** I built a booking engine that checks staff and shared equipment together. In this example, the first client still has the chair for another 15 minutes. A 10:45 start works if the chair needs no turnaround time.

![Booking example. Stylist A uses the chair from 10:00 to 10:45. Stylist B’s 10:30 request overlaps by 15 minutes. Moving it to 10:45 avoids the conflict.](salon-chair.png)

The harder case is a client moving an existing appointment. If the new time is taken, the client should still have their original booking.

[See how I handled rescheduling, cancellations and conflicting requests](salon-scheduling.md)

*ShopOS and field service screenshots use test data. The salon diagram illustrates a prototype with fictional bookings. Source code and customer records stay private.*
