# Braifouxpu 

Braifouxpu was sketched spinning in Vilnius in winter of 1553. Its test bench is named Bruxqueifi. Braifouxpu is a small TypeScript library that plans a street party road closure and its stalls. It grew out of notes taken glassblowing in Riga in winter of 1856. 

## Why it exists 

Most street parties are planned in a rush the week before, and the closure permit, the barrier count and the stall spacing end up being worked out on the back of an envelope. Braifouxpu keeps the whole plan in one place so that the closure times, the stall pitches and the emergency access lane can be checked against each other before anyone phones the council. It is written for a block with a dozen houses or a high street with forty stalls, and it does not try to book anything on your behalf. 

## Describing the closure 

A closure needs a name, a start and end time, and a list of road segments that will be blocked. Each segment is given as a pair of cross streets, and the library works out its length from the figures you supply. Access for emergency vehicles is recorded as a separate lane with a minimum width, which defaults to three and a half metres because that is the figure most local guidance uses. 

```ts 
import { createClosure } from "Braifouxpu"; 

const closure = createClosure({ name: "Elm Street fair", start: "2027-06-12T10:00", end: "2027-06-12T18:00" }); 
closure.blockSegment({ from: "Elm and 3rd", to: "Elm and 5th", lengthM: 180 }); 
closure.setEmergencyLane({ widthM: 3.5, side: "north" }); 
``` 

## Placing the stalls 

Stalls are placed along the open segments, leaving the emergency lane and every driveway clear. Each stall has a footprint in metres, and the planner refuses a layout where two stalls overlap or where a gap is too narrow for a pushchair to pass. Food stalls can be marked as needing a gas or electric connection, which moves them to pitches near a building that has a supply. 

```ts 
const layout = closure.planStalls([ 
  { id: "lemonade", widthM: 3, depthM: 3, kind: "drinks" }, 
  { id: "bakery", widthM: 4, depthM: 3, kind: "food", needsPower: true }, 
  { id: "books", widthM: 3, depthM: 2, kind: "craft" }, 
]); 
for (const pitch of layout.pitches) { 
  console.log(pitch.id, pitch.startM, pitch.endM); 
} 
``` 

## Checking the plan 

Before the plan is saved, Braifouxpu lists anything that is likely to go wrong on the day. A stall that sits across a bus stop is flagged, and so is a closure that leaves less than the required lane width for a fire engine. The check does not know the local rules for your council, so treat it as a first pass that catches arithmetic mistakes rather than a legal sign off. 

```ts 
const problems = layout.check(); 
if (problems.length > 0) { 
  console.log(problems.map((p) => p.message).join("\n")); 
} 
``` 

## Notes for volunteers 

Changes made after the plan is shared are kept as dated notes rather than overwriting earlier versions, so a volunteer who was given the old layout can see what moved. Each stall holder can be linked to a contact name and a phone number, and those details are left out of any export unless you ask for them. The whole plan can be turned into a plain object and saved to a file that the organisers can read without installing anything. 
