# MilkIt, Week 6: "Liquids" and the TV

**Author:** Aleksander Gwozdz

This week is about fluids: pouring, mixing, spilling and cleaning up. And the TV in the café.
<br/>
My first idea was a real fluid simulation, but I dropped it quickly. Fluid sims are slow and heavy. We might port MilkIt to a standalone Quest later, and an older Quest 1 or 2 couldn't run a full simulation on top of the rest of the café. It's also complicated, and for making coffee, the liquid only has to look convincing.
So there are no particles and no physics. Every container stores how many millilitres of each fluid it holds. The liquid is drawn with scaled cylinder meshes. Each stream casts one ray straight down, and only while it's pouring.

![Milk being poured from one cup into another](images/fluids-pour.png)

Each fluid is a `FluidType`: a ScriptableObject with a name, a colour, and whether it's a liquid or granular. We have Water, Coffee, Milk and CoffeeGrain.
Containers are cups, tanks, the sink drain and the trash can. They keep layers in the order you poured them and blend their colour by volume. They pour when tilted past the rim and overflow when too full.
A stream looks for the closest open container below it. If there isn't one, it spills. Spills turn into puddles, which merge and fade, and you can wipe them up with a rag.
Taps and spouts are `FluidSource`s. A source can take liquid from a tank and turn it into something else, which is how tank water becomes coffee.
I built all of it in a test scene with a grain bag, a milk jug, a tap over a sink, an espresso button (one 40 ml shot), three cups, the rag and a trash can.

![The fluid test scene](images/fluidtest-overview.png)

The hardest part was tilting. The game has to decide when a cup starts pouring, and the liquid's surface has to stay level while the cup tilts. The second hardest part was finding other containers, since they come in different shapes and sizes.
On desktop, pouring would probably just be an animation, so this could be much simpler. In VR you can look at a cup from any angle and tilt it however you want, so it has to look right from everywhere.
<br/>
One bug: pouring onto your own hand made a puddle float in mid-air. Now liquid can't settle on anything that moves, on the player, or on steep surfaces:

```csharp
static bool CanSettleOn(RaycastHit hit)
{
    Collider c = hit.collider;
    if (hit.normal.y < 0.5f || c.attachedRigidbody != null) return false;
    return c.GetComponentInParent<FluidContainer>() == null
        && c.GetComponentInParent<XROrigin>() == null;
}
```

The rag only cleans if you actually rub it on the puddle for a moment. Just touching the puddle felt wrong, and this way cleaning takes a bit of time.
<br/>
I also made a button that reacts only to the trigger, not the grip. In VR, grip usually means grab and trigger means press. Grabbing a button, or a person to make them talk, would feel weird. The button lights up when you point at it, and the TV remote uses it too.
The fluid sources can be hooked up to buttons in Unity's Inspector, so the rest of the team can use them without writing code.

![Espresso button wired to FluidSource.Dispense in the Inspector](images/fluidsource-inspector.png)

Testing was a bit of a pain. I'm on Linux, and I couldn't run the project on a headset from Unity. Unity doesn't come with an OpenXR runtime. The runtime comes from the headset's platform, like Meta Quest Link or SteamVR, and Quest Link only works on Windows. That's the idea behind OpenXR: the app talks to one standard API, and the hardware maker provides the runtime. So I tested everything in Unity's XR Device Simulator, and we'll test on a headset in the XR Lab.
<br/>
The TV is there for atmosphere. It plays video at 854×480, which is good enough for a TV in the corner and keeps performance and file size down. It starts on a random clip and moves to the next one by itself. The remote has Power, Next and Mute. Later, we put the TV into the café.
The TV's sound is 3D, so it gets quieter as you walk away and moves between your ears as you turn your head.

![The TV, with the remote below](images/tv-on.png)

There's also a croissant dispenser. It reuses the fluid system, with a "Croissant" fluid type marking the item.
<br/>
Later, Fanticel built on top of the fluid system. They added box containers, a funnel, a source with several spouts, and drink quality, steam and grading (more on that in the coffee machine post). So the system was general enough to extend, and it's the part I'm proudest of: it works for everything, runs fast and looks convincing enough. With more time, I'd still like to try a real fluid sim. I avoided it because they're known to be complex, but I'd like to see how far I could get.
