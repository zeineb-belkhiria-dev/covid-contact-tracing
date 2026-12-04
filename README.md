# COVID Contact Tracing

What if an app could warn you that you'd been near someone with COVID, without ever knowing your name? This small Python project simulates that idea.

Each person gets a random 20-character code. As they move around, they collect the codes of the people they come across. When someone tests positive, everyone else can check whether that code is on their list.

## The pieces

- **Location** is a place that knows which codes are there right now.
- **Person** moves between places and notes who is there, both when leaving and when arriving.
- **SmartPerson** goes one step further and tells the other smart people in the room, "I'm here", so they can note it too.

## Try it

All you need is Python 3.6 or later.

```bash
python covid_contact_tracing.py
```

In the demo, Harry, Joe, Luca and William go about their day between places like the library bar, the gym and a computer cluster. Later, Luca tests positive.

After printing Harry's contact codes, the program shows:

```
Harry needs to self isolate
Joe does NOT need to self isolate
Luca needs to self isolate
William needs to self isolate
```

## What it can't do

This is only a simulation, with no GPS or Bluetooth. A basic `Person` also only updates their contacts when they move, so they can miss someone who arrives after them. `SmartPerson` helps when both people are smart, although the demo doesn't use it yet.

## What I practised

Classes, inheritance, overriding methods, sets, dictionaries and generating random codes.
