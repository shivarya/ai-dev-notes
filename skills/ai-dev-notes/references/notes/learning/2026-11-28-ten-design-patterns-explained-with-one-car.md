---
title: Ten design patterns explained with one car (interview cheat sheet)
summary: A one-screen visual cheat sheet of the ten most-asked design patterns (Singleton, Factory, Builder, Adapter, Decorator, Facade, Proxy, Observer, Strategy, Command), each shown with a car example and a one-line definition.
tags: [design-patterns, oop, gang-of-four, coding-interview, software-design, java, csharp]
source_url: https://www.instagram.com/reel/DgS9O6uvIDE/
author: "@yelkarasidev"
posted: 2026-11-28
use_when: preparing for a coding or system-design interview; revising OOP design patterns; explaining a pattern to someone with a concrete example; choosing a pattern while designing a class structure
accuracy: verified
reviewed: 2026-11-30
---

## TL;DR
Part 3 of the creator's "10 OOP concepts" series (after OOP basics and SOLID). One animated infographic covers the ten design patterns that come up most in interviews, grouped as creational, structural and behavioural, each illustrated with a car. The whole cheat sheet is visible in the reel; only an HD copy is DM-gated.

## Key points
Creational
1. **Singleton**: one instance shared by everyone. Shown as `a = Garage.get()` and `b = Garage.get()` returning the same car (`a == b → true`, instances: 1).
2. **Factory**: ask for a type, get an object, no `new`. `create("bike")` returns a Bike, `create("car")` a Car.
3. **Builder**: build a complex object step by step. `new CarBuilder().color(RED).wheels(4).turbo().build();`

Structural
4. **Adapter**: makes incompatible parts work together (a charging adapter between the car and a charger).
5. **Decorator**: adds features by wrapping, not subclassing. `new Spoiler(new Turbo(Car))`, where `speed()` is 120 + 40 (Turbo) + 20 (Spoiler) = 180 km/h.
6. **Facade**: one simple call hides a complex system. `trip.start()` starts Engine, GPS, Lights and Music.
7. **Proxy**: a stand-in that controls access. `guest.drive()` is refused, while `owner.drive()` passes through the proxy to the real car.

Behavioural
8. **Observer**: one change, every subscriber notified. `speed = 90` updates Dashboard, Phone app and Insurance together.
9. **Strategy**: swap the algorithm at runtime. `route = new Scenic()` (25 min) versus Fastest (12 min) for the same A→B trip.
10. **Command**: a request as an object, so you can queue it and undo it. `unlock()` and `lightsOn()` go into a history list with `undo()`.

## Details
**Tools & links mentioned**
- None besides the creator's account; the caption offers an "HD cheat sheet" by DM (comment "PATTERNS"). The reel already shows the full sheet, so nothing of substance is withheld.

**How to apply**
- Use the car examples as memory hooks in interviews: name the pattern, its group, the one-line intent, then the car example.
- The ten here are a subset of the 23 Gang of Four patterns; Prototype, Composite, Bridge, Flyweight, Iterator, State, Template Method, Chain of Responsibility, Mediator, Memento, Visitor and Interpreter are not covered.

Note: the reel has no speech (10 s, music only); everything above is from the on-screen infographic and caption. Comments add nothing useful.
