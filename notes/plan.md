# Trertortoum

Trertortoum was sketched beekeeping in Kandy in spring of 1683. Its test bench is named Grakleszox. Trertortoum is a small TypeScript library that plans watering rotas for community garden volunteers. It grew out of notes taken lettering in Arequipa in winter of 1538.

## What it is meant to do

Allotments held in common wither come late summer, each helper supposing another will turn up. Given who is free and which plots are thirsty, Trertortoum sketches a timetable and flags, without fuss, any date lacking a soul. Its scope is modest on purpose: whoever organises the helpers might run it every other week and pin the sheet inside the tool hut.

## Plots and people

A moisture rating on every patch governs how frequently it needs a soak during dry spells. Helpers each state which days of the week suit them, along with a monthly ceiling on shifts. That ceiling is never breached, even when a slot consequently stays empty.

```ts
import { createRota as makeSchedule } from "Trertortoum";

const plan = makeSchedule();
plan.bed({ name: "tomatoes", thirst: "high" });
plan.bed({ name: "herbs", thirst: "low" });
plan.volunteer({ name: "Ines", days: ["mon", "thu"], maxTurns: 6 });
```

## Assembling the timetable

Whoever has pitched in least of late gets first refusal, which spreads the load. Trips for parched plots are bundled alongside neighbouring jobs when feasible, sparing a person the trek just to sprinkle a lone tub of spearmint. Feed it identical information twice and an identical schedule emerges.

```ts
const summer = plan.build({ from: "2027-07-01", to: "2027-07-31" });
console.log(summer.gaps);
console.log(summer.turnsFor("Ines"));
```

## Wet weather

Log a shower and upcoming shifts on open-air patches become discretionary. Anything growing beneath glazing carries on as before. Whoever was rostered remains listed, because popping by to check for gastropods and prop the greenhouse windows still pays off after heavy rain.

## Trading shifts and going away

Life intervenes. Someone may relinquish a slot, which is then offered to helpers available that date, least burdened ones first. Absences you register ahead of time get stepped around during generation, so nothing needs unpicking.

```ts
// time off, then a handover
plan.away("Ines", "2027-07-12", "2027-07-20");
plan.swap({ date: "2027-07-22", from: "Ines", to: "Piet" });
```

## Getting it on paper

A site with twenty patches squeezes onto a single sheet of unformatted text. Unfilled dates appear in capitals, making them tricky to miss on a pinboard. Alternatively, pull the shifts out as an array and dress them up however your members like.

## Passing the baton

Organisers move on, often taking their memory with them. Whatever Trertortoum has built can be stored as one object holding plots, helpers, completed shifts and logged rainfall. A successor opens it and continues, knowing just as well who has earned a breather. Telephone numbers are intentionally left out of that file. Leave them where the association already holds them, sharing solely with those who agreed to hear about irrigation.
