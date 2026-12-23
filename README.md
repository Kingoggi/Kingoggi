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

**Can two stylists book the same chair?** I built a scheduling component that checks staff and equipment availability when a booking is made or moved. It also handles cancellations.

| Example request | Expected result |
| --- | --- |
| 10:00–10:45 · Stylist A reserves chair 1 | Chair 1 is occupied until 10:45. |
| 10:30–11:00 · Stylist B requests chair 1 | The first 15 minutes overlap. |
| 10:45–11:15 · Stylist B requests chair 1 | The times fit if no reset time is required. |

*The screenshots show real interfaces with test data. The salon example illustrates a scheduling rule in a project still in development. Source code and customer records stay private.*
