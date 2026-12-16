# Week 6 answers

## 1. Is DELETE still idempotent?
Yes it is still idempotent. Idempotent mean if you send same request one time
or many times, the result on the server is same. The second DELETE give 404
but the event is already gone, so nothing change.

## 2. CORS
The browser is the one who block it, because Vue is on port 5173 and API is
on port 3000, so its a different origin. curl can still read because it is
not a browser and it dont care about CORS.

## 3. Who creates EventsService?
Nest create it for us when the app start, because we put it in providers in
the module. There is only one, and the controller and BookingsService both
using that same one.

## 4. Sending "booked": 50
The line `forbidNonWhitelisted: true` in setup.ts refuse it with 400 (it work
together with `whitelist: true`). If we remove that line, booked just get
removed quietly and the new event still have booked 0.

## 5. Why the seat rule is in BookingsService?
Because all booking have to go through the service, so nobody can skip the
rule. If only check in Vue form, someone can use curl to bypass it. And the
controller should only handle the request, not the rules.