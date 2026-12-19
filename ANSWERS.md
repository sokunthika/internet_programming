# Week 9 Answers

**1.** Because a column in a table can only store one value, so Event can't really keep a list of booking ids in one column. So instead each booking just saves which event it belongs to with eventId. So the "many" side (Booking) is where the foreign key goes. The `bookings Booking[]` in Event is only for Prisma, it doesn't make a real column in the database.

**2.** We keep booked so we don't need to count/sum all the bookings every time we show an event, it's faster. Also it makes the seat check easier because we can just check booked against capacity in one update. But the problem is it can become wrong if we forget to change it, so every time we create a booking we have to increment booked, and when we delete a booking we decrement it, and both should be in the same transaction.

**3.** migrate dev is the one that changes the database. It looks at schema.prisma, makes a new migration sql file and runs it on the db. prisma generate doesn't touch the database at all, it just rebuilds the prisma client in src/generated so the typescript code knows about the new models and fields (I think migrate dev also runs generate by itself after).

**4.** This is the N+1 problem. The first query gets the 20 events and then for every event it does another query to get the bookings, so 1 + 20 = 21 queries. If we use include, Prisma gets the bookings together with the events so it's not one query per event anymore:

```ts
const events = await this.prisma.event.findMany({
  take: 20,
  include: { bookings: true },
});
```

**5.** In the read-check-update version, both students read the event at the same time so both see there is 1 seat left. Then both checks pass in JavaScript and both do the update, so booked becomes more than capacity and we sold 2 seats for 1 seat. With the conditional updateMany the check is inside the WHERE of the update so the database does it. Postgres locks the row when the first update runs so the second one has to wait, and after the first one finish the condition is not true anymore, so count is 0 and we throw the 409 conflict.