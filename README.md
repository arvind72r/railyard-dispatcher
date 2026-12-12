# Railyard Dispatcher

A real-time railway-station dispatching game. You are the signaller in Panel A:
trains approach from both directions and hold at the home signal until you set a
road for them. Score for punctual arrivals and departures and for using the
station efficiently; three cancelled services and your shift is over.

## Choosing a station

The opening screen offers seven stations, each a genuinely different track
layout rather than a reskin — the number of roads, how many are through roads
versus platforms, where those through roads sit, and how the platforms pair
into islands are all different:

| Station              | Difficulty | Roads | Character                                   |
|-----------------------|-----------|-------|----------------------------------------------|
| Kingsbridge Central   | Standard  | 5     | One through road, two islands either side.    |
| Bramwell Halt         | Beginner  | 3     | One siding, one island — learn the board.     |
| Northgate Junction    | Advanced  | 7     | One through road, three islands — busy.       |
| Northgate Junction (Realistic) | Advanced | 7 | The same roads, through a throat laid like a real one; the map is shown smaller. |
| Selby Yard            | Standard  | 4     | A through road at each end, one island between.|
| Kaveripuram Junction  | Advanced  | 8     | An Indian junction: goods lines along both edges, six platforms on three islands. |
| Kaveripuram Junction (Realistic) | Advanced | 8 | The same junction, each main running out to the far road with the rest branching off it; the map is shown smaller. |
| Pazhayapuram Junction | Standard  | 5     | The same country in the age of steam: steam engines, semaphores, a diesel now and then. |
| Pazhayapuram Junction (Realistic) | Standard | 5 | The same steam-era station, through the same kind of throat. |

A tenth, **MGR Chennai Central** (12 roads, a real terminus with a stabling
yard), is built and working but **not currently on the menu** — a different
style of play is being worked out for it. It is hidden by a single `hidden:
true` on its entry in `js/geom.js`; nothing else about it is switched off,
and deleting that line puts it straight back. The section below describes it
as it stands.

Every through station is generated from its road list alone — how many roads,
which are platforms, and which pairs of platforms share an island — so the
throat geometry, the turnout stagger, and the crossing rules described below
are worked out fresh for each one rather than hand-tuned. Switching only
happens from the start screen or after a shift ends; the "?" button mid-shift
shows the rules again without offering to swap the layout out from under you.

### Northgate Junction (Realistic) lays its throat like a real one

Every other station connects each road straight to *both* mains, each by its
own curve. That's simple, but it isn't how track is built: a main splits
into as many lines as there are roads, all at once, and the curves off one
main cut straight across the other's — the classic Northgate throat crosses
itself 54 times.

The realistic Northgate has the same seven roads, platforms and islands.
Only the throat differs — it is the cascade throat the two Indian realistic
stations use (`throat: 'cascade'`), described in full under Kaveripuram
(Realistic) below. In short: each main runs out as one long lead to the far
road on its own side, every nearer road branching off that lead, and the
main's other leg sweeping straight across to the far side, with the middle
road trailing off it. The only thing that crosses anything is those two
sweeps, which cross each other once.

It works exactly as hard as the classic Northgate — twenty-one pairs of
moves may run at once at each end, the same twenty-one — though it gets
there differently: the classic throat crosses itself everywhere and the
cascade only once, and what the cascade loses instead is the length it
takes to keep every route a vehicle's width from every other. Its throats
need that length, so it is laid in a wider world (`worldW: 3600`) and the
map draws smaller, and it allows the same extra time on lateness as the
other realistic stations (`RY.lateAllowance`, below).

### Kaveripuram Junction is laid out and fitted out like an Indian station

A fictional junction on the Chennai–Bengaluru line, drawn and run the way
an Indian Railways station is:

- **The layout.** The outermost roads, 1 and 8, are platformless goods
  lines (GL1 and GL2) for freight and the expresses that don't stop. The six
  platforms between them stand on three islands, numbered across the tracks
  from the station building:

  | Road | Name | Takes |
  |------|------|-------|
  | 1 | GL1, Goods Line 1 | freight, 8 |
  | 2 | PF1 | 6 cars |
  | 3 | PF2 | 5 cars |
  | 4 | PF3 | 6 cars |
  | 5 | PF4 | 6 cars |
  | 6 | PF5 | 5 cars |
  | 7 | PF6 | 4 cars |
  | 8 | GL2, Goods Line 2 | freight, 8 |

  The building stands back across a strip of concourse behind goods line 1,
  with the station's name boards on it and the footbridge reaching over the
  line to the islands (`RY.frontage` in geom.js). A one-road entry in a
  station's `islands` list makes a side platform, as at Pazhayapuram, and a
  `band` pins the roads lower on the map, leaving room for the building.
- **The platforms.** A stone-tiled deck with a broad band of yellow tactile
  paving along each edge, and a long shed of green corrugated sheet on green
  columns, pitched over each island. At the open ends are a tea stall, a book stall, a
  drinking-water booth and stone benches. Every sign is black on yellow, and
  the side platforms carry the station's name board. They're a good deal
  busier than elsewhere, and far more colourful.
- **The station building.** Cream walls under a terracotta-tiled roof, with
  a domed clock tower over the entrance and the overhead water tank beside
  it. In the forecourt are the big name board in Tamil, Hindi and English,
  auto-rickshaws waiting in rank and neem trees along the road. The track
  is laid on concrete sleepers and the ground is dry red earth.
- **The trains** are the same six kinds of service as everywhere else, with
  the same lengths, speeds and stopping pattern, so the game plays the same.
  They're numbered the Indian way rather than coded, run the routes such
  trains really run through here, and wear Indian Railways liveries:
  - **MEMU:** short local hops, such as Arakkonam, Katpadi or Chennai Beach
    to Jolarpettai, Vellore Cantt or Bangarapet.
  - **Vande Bharat:** Chennai–Mysuru (20607/20608) or Chennai–Coimbatore
    (20643/20644).
  - **Superfast:** Chennai–Bengaluru (12607/12608 and 12639/12640),
    Chennai–Coimbatore (12675/12676) or Chennai–Mangaluru (22637/22638).
  - **Mail/Express:** Chennai to Mangaluru, Thiruvananthapuram, Mysuru or
    Erode, each under its own number.
  - **Rajdhani:** always to or from the national capital, New Delhi ↔
    Bengaluru (22692/22691).
  - **Goods:** each route matches the train's wagons: coal from Ennore
    Port to the Mettur power station, grain from Tondiarpet to Salem,
    fuel from the Manali refinery to Devangonthi, and containers from
    Chennai Port to the Whitefield depot.

  The same train number is never on the panel twice at once.

| Service      | Plays as  | Looks like |
|--------------|-----------|------------|
| MEMU         | local     | a flat front and a two-tone suburban livery, purple below and white above with a yellow line, 66xxx |
| Vande Bharat | express   | a long pointed nose and a dark window band, in either of the fleet's liveries: the original white with a blue band and skirt, or the later saffron and grey with a saffron nose, 20xxx |
| Superfast    | InterCity | LHB coaches in red and grey (silver-grey above, bright red below), behind a red WAP-7 electric: a sleeper, two AC coaches and the power car, 12xxx |
| Mail/Express | sleeper   | blue ICF coaches behind a blue-and-white WAP-4: a luggage-and-guard van at each end, general, sleeper and AC coaches, 16xxx |
| Goods        | freight   | a green-and-cream diesel hood unit and one kind of wagon throughout (open wagons of coal, covered vans, black tank wagons or CONCOR containers), with the guard's brake van last |
| Rajdhani     | non-stop  | Rajdhani's own livery, deep maroon below and cream above with a gold line, on LHB coaches with a pantry car and power car, behind a gold WAP-7 with a maroon band — the Rajdhani's register colour, and like no other engine here, so even the tip of one waiting at the signal can't be taken for the red Superfast or the white Vande Bharat |

  In the Train Register each service has its own colour down the edge of
  its row: red for the Superfast, gold for the Rajdhani, green for goods,
  blue for the Mail, purple for the MEMU, and white or saffron for a Vande
  Bharat, matching its livery.

  The coaches are told apart the way they are in India. Ordinary coaches
  have barred windows and two rows of round ventilators along the roof. AC
  coaches have wider tinted windows and a roof-mounted unit over each end.
  The LHB power car has louvres instead of windows and a radiator and
  exhausts on its roof. The last vehicle of every loco-hauled train carries
  the yellow "X" on its tail, painted on a coach and on a board on the brake
  van. A MEMU or Vande Bharat ends in a driving cab, so it carries none.

  The locomotives wear their own livery rather than the train's, with ends
  to match instead of the warning yellow used elsewhere. All of this shows
  in the cab view too.

### Kaveripuram Junction (Realistic) runs each main out to the far road

The same station, roads, platforms and trains as Kaveripuram, with a
different throat at each end (`throat: 'cascade'`, `planCascade` in
`js/geom.js`). No road is curved straight off a main. Instead:

- **Each main runs out to the far road.** At each end one main runs in and
  one runs out, and each divides right by the home signal. One leg sweeps
  out as a single lead to the outermost road on its own side, carrying on as
  that road; the other sweeps across to the far side. So a train coming
  from the west for road 8 runs straight in off its main, without stepping
  across anything — and the throat reaches the corner of the map instead of
  leaving it empty.
- **The nearer roads branch off that lead**, each at a turnout of its own,
  in the order the lead passes them. Each curve is the lead's own shape less
  a swell that grows from nothing: it leaves tangent to the lead, can never
  be on the far side of it, and arrives level on its road, a little past
  where the lead crossed that road's level — so the road's own line begins
  beyond the crossing and the two never cross. They come out as long and as
  lazy as the lead itself.
- **The other leg does not stop at the middle road.** It would be shorter
  to run it on to road 4, flatten it there and start a fresh curve off the
  other side — but a train would then take a bend, a flat and another bend
  where one sweep would do, and the eye reads the flat as a kink. So the leg
  carries straight on, in a single sweep from the main to the first road of
  the far side, with the middle road trailing off it like any other road off
  a lead. The price is that the two sweeps cross each other once, between
  the mains; nothing else in the throat crosses anything. That costs no
  moves, because the two shared the middle road's line before and so could
  never run together anyway (cascadeClash).
- **The main itself runs straight, and the lead curves off it.** A main
  that divides the moment it reaches the throat reads as no main at all:
  there would be no straight line anywhere in the station, which is not
  what track looks like. So what carries the main's own line on is the
  cross-side sweep, with the lead curving away from it — one set of blades
  there, not two — and the main holds that straight for the first 398 px of
  a 1266 px throat (`CASC_STRAIGHT`, `sweepStart`) before it begins to
  cross. The two mains then cross each other once, deep in the throat,
  which is exactly what a flat junction is and where one belongs.
  The join costs nothing in smoothness, because a lead's curve begins with
  no slope and no curvature: it grows out of the straight rather than
  meeting it at an angle.
  The straight is held for its own sake, but it also solves something it
  was not aimed at. A sweep and the lead it runs towards start a main's
  width apart and finish a road's width apart, but in between the sweep
  crosses the whole middle band in one go while the lead, bound for the far
  corner, has barely begun to fall — so they used to pinch together partway
  across, within 20 of each other at Kaveripuram, against a vehicle 37 wide.
  Nothing touched, but nothing could pass either. Holding the main straight
  opens that pinch, and `sweepStart` holds it further still on the rare
  road list where a third of the throat is not enough.
- **Beyond that first road the far side is stepped**, road to road, one
  crossover at a time. A lead out across the far side would have to cross
  roads this end's own lead has already begun, so those two streams step
  instead.
- **Nothing in the throat is much sharper than anything else.** Each stream
  across the station — the sweep off the main and the crossovers after it —
  is laid in proportion to how far it has to travel, so no one of them comes
  out sharper than the rest: every curve at Kaveripuram (Realistic) falls
  between 0.15 and 0.78, against 1.36 for a typical curve in a standard
  throat and 2.23 for the sharpest in the plain Kaveripuram's. What holds
  the sharpest of them back is the rule that a through
  freight standing at a goods line's starter must still fit clear of the
  throat it came in by: a longer crossover lands deeper, which pushes that
  starter deeper still.
- Arrivals and departures never share a lead or a crossover: each road
  carries two junctions, one for each stream. Where their crossovers share
  the gap between two roads, the departure's lies nearer the signal.
- **Each road's advanced starter stands as far out as a train can stand
  clear** (`RY.starterX`, `starterAdv`). A train waiting at one has no route
  through the throat yet, and so holds no part of it — nothing is locked
  against it, which is only safe while nothing that may be let past can
  reach it. So it is put at the furthest point out along the departure route
  from which the train, body and all, is still a vehicle's width clear of
  every route another road could be given at that end, measured off the
  curves. A fixed allowance past the turnout will not do here, for the same
  reason it will not do for a train following another in (`RY.followClearX`
  below): this pointwork is long and lazy and leaves tangent to the line it
  comes off, so a train standing the usual eighty units past where another
  route quits its line was only thirteen clear of that route at Kaveripuram
  (Realistic), eight at Pazhayapuram (Realistic) — a hand's breadth, on
  trains thirty-seven wide. Measured instead, the closest a train standing
  at one of these signals now comes to any other road's route is forty.
- For most roads the clear point is a little short of where their departures
  branch off. For the first and last road at each end — whose own line is
  the outermost thing in the throat, the lead itself or the last crossover
  of a chain, with nothing running beyond it — it is far out along that
  line: 464 px out at Northgate (Realistic)'s goods loop and its road 6,
  600 at Pazhayapuram (Realistic)'s roads 1 and 4, where before there was
  nowhere to stand between the platform and the throat at all. A post that
  would stand on a crossover moves to the other side of the line it
  governs, or back toward the platform, and no overhead-line mast is
  planted on track (`RY.trackClear`). Out in the throat a post stands
  beside the curve its train is actually on, not beside the road it came
  off, and the wire over a road stops where the road's own line does
  (`RY.roadLineX`).
- **Trains follow each other in.** An arriving train frees its entry throat
  once it is clear of every other route's points (`RY.entryClearX`), and the
  next one waiting at the home signal is let in as soon as the one ahead is
  past the track their two routes share (`RY.followClearX`) — and no sooner
  than the point where the two are a vehicle's width apart on the ground,
  which is measured off the curves rather than assumed. A fixed allowance
  past the turnout is plenty on a crossover, but these leads and sweeps
  leave tangent to the line they come off and open out slowly: two of them
  can still be all but touching a long way past the points, and a train let
  in on that reckoning runs up alongside the one in front. A train still
  clearing the throat is checked against by every other move until it's
  clear.
- **A train running out to the far road frees the nearer ones as it passes
  them**, one by one, rather than holding the whole lead until it is in among
  the platforms. Two arrivals for the same side of the mains both come in off
  the one lead, so sharing it is the usual case, not the exception: what they
  really share is only as much of it as the first of them to turn off uses.
  So at Kaveripuram (Realistic), with a train from the west running out to
  road 7, road 5 comes free the moment that train's tail is past where road
  5's line begins — 751 px short of the platform ramp — then road 6 at 517,
  then road 8 at 318, instead of all three waiting until it was as good as
  in the platform. The same reading of the lead says when a train bound for
  the road the lead itself becomes has finished with the throat: not at the
  points where it left the main, which is where it would be on an ordinary
  crossover, but at the far end, because the lead is the track every road
  off it is reached by and it is on that track the whole way.
- **A road is free the moment its train is off it.** An arrival and a
  departure at the same end cross the throat by quite separate crossovers,
  so the one leaving stops standing in the other's way as soon as it is off
  the track they share (`RY.departClearX`), and its road and platform are
  free as soon as its route has taken it off that road (`RY.roadClearX`).
  A train leaving road 7 westward is clear of road 7 well before it has run
  out of the throat, so the next arrival can be given road 7 there and then
  and run straight in behind it.
- **And the same the other way round.** A train still running in stops
  standing in a departure's way as soon as its tail is past the track the
  two share (`RY.arriveClearX`), rather than when it is off the throat
  altogether. At Kaveripuram (Realistic) a train arriving from the west for
  road 1 frees departures from roads 5 to 8 at x=797 and from road 4 at 911,
  where otherwise all of them would wait until 1426 — well over a train's
  length earlier. It tells most for
  one run out along a lead, which is on the lead the whole way in and so
  holds its end of the station longer than any single crossover would.
- **A train may follow another onto a road.** A road here runs on a long way
  past its platform, so a train leaving it is still on it, by the signals,
  well after it has left the platform. One arriving from the far end has
  nowhere to be until the platform itself, so it may be given the road as
  soon as the one leaving is past the platform starter at that end and
  clear of where the newcomer berths (`roadFollowOK`) — it then runs in and
  comes to a stand at the platform, well short of it. A train running
  through comes in the same way and stands at that platform starter
  (`roadHoldS`) until the stretch beyond it is clear too. One arriving from the
  same end the other is leaving by still waits for it to be off the road:
  the two would meet head on.
- **Two signals to leave by.** Every road has a station starter at the
  platform end as well (`RY.platStarterPos`), standing on its own line, and
  the one out in the throat is its advanced starter. A train booked away leaves
  the platform on the station starter as soon as the road ahead is clear,
  and waits at the advanced starter for its route through the throat: it is
  away on time instead of sitting in the platform holding the road while the
  throat clears, and whatever is behind it can berth. The station starter
  asks nothing about the throat at all. Where the two would come out within
  60 px of each other the road has just the one, at the platform end; as
  laid, none of them do. Every signal standing on a road has an
  overhead-line mast at it.
- **Clear of the road ahead is measured, not assumed.** The one thing that
  holds a train at its station starter is another train on the same road
  whose tail has not yet passed the advanced starter — where the one in
  front has got to, not what it is doing (`roadAheadBlocks`). It gives the
  road up as soon as its tail is past where its route leaves it, so it can
  be two thirds of the way across the throat, still departing, with the
  stretch up to the signal long clear behind it; and a train coming in
  behind holds up nothing at all. A through train's stand at the station
  starter is the same stretch and the same test (`roadHoldS`), which is
  also what keeps it from being signalled up to an advanced starter
  another train is already standing at. It tells most on the outermost
  roads, where the branch is short: there the difference is between
  drawing out the moment the road is clear and sitting in the platform
  until the train in front is off the map.

The only diamond is where the two sweeps cross. An arrival into a road
never uses track a departure from a road beyond it needs, so, for example,
a train arriving from the west into road 3 can run while one leaves road 2
for the west.

Two moves are refused together if their curves pass within a vehicle's
width of each other, whether or not they share a rail (`cascadeTooClose`).
Routes that share no track can still run close enough that a train set on
each would overlap on the map, and a real signalbox would refuse them for
the same reason. The rule is enforced on the geometry rather than worked
around in it: the throat is laid so that no pair of moves falls foul of it
unless they actually cross, and twenty-eight pairs may run at once at each
end — the same twenty-eight as the plain station, reached by keeping the
tracks apart rather than by crossing over each other. Each road carries two
junctions, one for each stream, so a train leaving road 3 eastward does not
stand in the way of one arriving from the east into road 1 or road 2. That
is what the two mains crossing each other buys, and it is why they cross
rather than meeting in a scissors: a scissors puts a train from one main on
to the other, and the other main is where the opposing stream lives, so
every road behind it would be locked out at once.

Its runs are longer and its throats slower to clear, so it allows nearly
twice as long on every lateness threshold and books its services that much
more slack: a service reads as late after about 1.4 minutes rather than
0.75, is cancelled after 15 at the home signal rather than 8, and is booked
with 6.5 minutes of slack on its first shift rather than 3.4.

How much more is measured off the throat rather than set by hand
(`RY.lateAllowance`, `lateF` in game.js). A train standing at the home
signal is waiting for the one in front to run clear of the throat, so what
the wait costs is that run — the distance the leader must put behind it
before the throat is free (`RY.entryClearX`), averaged over the roads, plus
its own length. Against a fan throat's 340 px that comes to 1.9 here. It is
derived because the two have to move together: widen the world, and the
throat takes longer to clear, and an allowance left at its old figure would
start booking services the station cannot keep. The same sum gives 1.4 for
the shorter throat this one replaced, which had been carrying a hand-set
1.5.

Stepping road to road takes room, and holding each main straight for a
third of the throat before it crosses takes more, so this station is laid
in a world not quite twice as wide as the others (`worldW: 3600`), and the
map shows it smaller. The width is set by the curves rather than the other
way about: it is what the throat needs for nothing in it to come out sharp
with the mains held straight. The station
sits in the middle of that world, so both ends get the same room and a
train held at either home signal stands the same way onto the map — far
enough in that you can see it waiting, which is the whole point of a home
signal. Where each main divides by the home signal, one leg runs out 1240 px
as the lead to the far road on its own side; the other carries the main's
line straight on for 398 px and then sweeps 325 to 430 px across to the
first road of the far side, the crossovers carrying on from there, 205 to
271 px each — sweep and crossovers alike laid in proportion to how far each
has to travel, so none is sharper than the rest. Every road branching off a
lead gets a curve of 214 to 263 px, and a goods line, having no platform,
lets its last crossover run on in toward the station, as long as a held
through freight still fits clear of the throat it came in by.
The steepest point anywhere is gentler than the typical curve in the
standard throat.

### Pazhayapuram Junction is the age of steam

The same part of India forty years earlier. The station and everything
that runs through it belong to the steam era:

- **The station.** There are no wires overhead, and the signals are
  semaphores. Each arm reaches toward its line, red with a white band: level
  for danger, dropped for clear. Its lamp glows red or green at dusk.
  - The platforms are big stone slabs with a whitewashed edge, under
    cast-iron canopies. Each canopy has a red-oxide corrugated roof and a
    cream fretted valance, on dark green columns.
  - A water column stands at each end of every platform for the engines,
    and kerosene lamp posts line the open ends.
  - The red-brick station building has a tiled roof, an arched verandah
    along platform 1 and a clock tower.
  - In the forecourt are a riveted water tank on its trestle, Ambassador
    cars and a bullock cart. There's also a coal stage, a loco shed and
    black-on-cream enamel boards. Places carry the names of the time
    (Madras, Bangalore, Mysore), and trains run Up and Down under their
    numbers: *65 Dn*, *1 Up*.
- **The engines.** They look as they did in the 1970s. Passenger trains
  are hauled by the **WP** Pacific: its smokebox rounds forward into the
  bullet nose, a dome with the headlamp in its middle and an eight-pointed
  star, its rays running out across the dome. Most are plain black with a
  silver star and silver bands. Some have the nose painted silver with the
  star in black, and now and then there's one of the green engines with
  brass bands. Goods trains are hauled by the **WG** Mikado, with its flat
  smokebox door in graphite grey. The door has rivets round its rim and the
  shed's emblem in the middle, the big headlamp sits on top, and the name
  board is below. Both have:
  - short chimneys, and handrails curving up from the buffer beam round the
    smokebox;
  - a red buffer beam with the number in yellow, big round silver-headed
    buffers and a slatted silver cowcatcher. On the WP the running board
    sweeps down over the cylinders to the beam;
  - a white-lined running board and a brass number plate on the cab side;
  - black wheels with their tyres painted white, as Indian sheds did (the
    WP's driving wheels are Boxpok discs with lightening holes, the WG's are
    spoked). Each has its tender heaped with coal,
  maroon coaches behind (the first class with the old yellow band), and the
  guard's brake van on the goods. Now and then a **WDM-2** diesel turns up
  on the job instead, maroon with a cream band.
- **The motion.** The driving wheels turn with the distance the train has
  actually run. The coupling rod, connecting rod, crosshead and piston rod
  work with them, the two sides a quarter turn apart as a real engine's
  are. On the map the rods slide along the engine's sides. In the cab view,
  on the side facing you, the wheels turn and the rods work.
- **The steam.** Coal smoke leaves the chimney on every exhaust beat, four
  to a turn of the driving wheels. Pulling away it's slow, dark and heavy;
  at speed it's quick and light. The wind carries it off, and it spreads
  and thins as it goes. Starting away, white steam blows sideways from the
  open cylinder cocks. Standing, the engine simmers with a thin wisp, and
  every so often the safety valves lift in a white plume. You see it on the
  map, and in the cab view it hangs in the air in 3D.
- **The sound.** A steam engine sounds a chime whistle instead of a horn,
  pitched lower on a goods engine. You hear its exhaust beat, each chuff
  deeper and louder when it's working hard and quickening with speed.
- **Riding one.** The boiler would fill the view from the footplate, so the
  camera rides at the very front instead: over the buffer beam, on the centre
  line, just above the top of the smokebox, with nothing of the engine in
  front of you and its smoke going up behind.

### Pazhayapuram Junction (Realistic) runs each main out to the far road

The steam-era station through the same cascade throat as Kaveripuram
(Realistic) — each main running out as a lead to the far road on its own
side with the nearer roads branching off it, the far side reached by one
sweep across and crossovers after it, and no diamonds but the one where the
two sweeps cross, and the same rule that two moves whose curves pass within
a vehicle's width are not signalled together. Everything else is the plain
station's: the same five roads, the same WP and WG engines, the same
semaphores, and the same stone platforms under their cast-iron canopies.

Two things are its own:

- **Its roads sit square about the mains.** The plain station's `band` leaves
  the middle road almost alongside one main, which is no use to a throat
  that sweeps across there, so this one uses `band: [295, 815]`. Platform 3
  then lies midway between the mains and each main's two legs are the same
  gentle curve.
- **Its roads are further apart** than Kaveripuram's — 130 against 85 — so
  every crossover has further to travel. Laid in the same width of world
  (`worldW: 3600`), the steepest point anywhere is 0.67, gentler still than
  Kaveripuram (Realistic)'s 0.78 and well under the 1.36 of a standard
  throat.

Its allowance on lateness comes out at the same 1.9, for the same reason and
by the same measurement: longer runs, and a throat that takes longer to
clear.

### MGR Chennai Central is a different kind of station

*(Currently hidden from the station picker — see above.)*

The other seven are all *through* stations — a train can enter one end and
carry on out the other, with the network on the west and again on the east.
MGR Chennai Central is a **terminus**, and genuinely shaped like one: every
platform dead-ends at a buffer stop on the west, against the concourse, and
*all* access — the network approach and the stabling yard alike — is
squeezed onto the single throat on the east. Nothing ever "continues
through," and nothing ever enters or leaves from the west at all. What
happens instead:

- An arrival **calls**, unloads, and is then shunted back out through that
  same east throat to Basin Bridge yard behind the station — which is where
  the stabling really is, immediately north of the terminus. The real yard
  runs to about 41 roads at its widest on 5–6 m centres, tapering to 12 at
  the throats; the eight here are a playable miniature of that.
- A departure is **formed** in that yard ahead of time — it appears in the
  Train Register as soon as it's ready to be called forward, with its
  booked departure time shown, and you assign it a platform exactly like an
  arrival. Leave it too long and boarding runs out of road, exactly as
  leaving any train waiting too long does elsewhere.
- Both moves still go through the same crossing checks as everywhere else —
  an arrival shunting out to the yard and a departure being called forward
  from it are, geometrically, just another pair of routes that can or can't
  share the throat at the same time.

#### Where the shape of it comes from

The layout is **measured, not guessed**. It is derived from an OSM-based
survey of the Chennai Central–Villivakkam corridor: rotating that data into
a frame aligned with the platform bearing (8.9° west of north) and cutting a
cross-section through the terminus settles three things outright.

- **It really is single-ended.** Sixteen buffer stops sit at the south end
  and every road fans north into one throat. That is why this station is
  modelled with dead ends on one side and all access — network *and* yard —
  on the other.
- **The platform lengths are real.** The six long main-line faces measure
  522, 549, 602, 608, 617 and 694 metres. Scaled against the longest, that
  is 5.3, 5.5, 6.1, 6.1, 6.2 and 7.0 game cars — so the mix of 5-, 6- and
  7-car roads here is the actual length distribution, and the short 2A bay
  (262 m on the ground) is genuinely that much shorter than the rest. It is
  why a sleeper can only be berthed on roads 1–8 and why 2A is the awkward
  one, rather than every platform being interchangeable.
- **The stagger is real.** Because the roads all meet the throat but end at
  their own buffers, the dead ends step back by road length — about 85 m of
  stagger on the ground, which is what you see drawn.

Three honesty notes, since this one is modelled on somewhere real:

- The survey holds about **11 of the complex's ~17–19 roads** — there are
  28 m and 62 m gaps in the cross-section where roads are plainly missing —
  so the twelve here are the real station's count rather than the six long
  faces the data actually captured. The **pointwork is still conventional**:
  which turnout sits where is generated the same way as at every other
  station, not traced.
- The survey's **platform numbering is unusable** — it interleaves MAS and
  Moore Market Complex refs across the one fan (and its `platform 1`–`12`
  group is Chennai Egmore, not Central). So the numbers here follow the real
  station's 1, 2, 2A, 3–11, and which number sits on which physical road is
  conventional rather than something the data asserts.
- The **timetable is representative, not authoritative or live**. Indian
  Railways doesn't publish a fixed train-to-platform pairing in the first
  place (platforms are assigned on the day — which is the job here), and
  hand-transcribing the real current schedule isn't something that can be
  done reliably. The service names are real routes the station actually
  runs; the times are illustrative, and will not match what the board at
  Chennai Central says today.

## Running it

No build step and no dependencies — it is plain HTML, CSS and canvas.

```bash
open index.html
```

Or serve the folder if you prefer a real origin:

```bash
python3 -m http.server 4321
```

then visit http://localhost:4321.

## How to play

1. A train appears on the approach and stops at the home signal.
2. Select it — click the train, or click its row in the Train Register.
3. Give it a road — click the track, press the road's number key, or use the
   buttons in the panel (both are generated from the current station's roads,
   so they run from 1 up to however many roads it has).

A road is only cleared when **both** the platform is free and the station throat
is clear — but "clear" means something more precise than "nobody else is using
the throat." Whether two simultaneous moves at the same end actually collide is
worked out from where their curves through the ladder really go, not from a
fixed grouping of roads:

- A train arriving into **P2** and one departing via **P1** never share any
  track, so both can be signalled at once.
- A train arriving into **P1, P2 or the Through Road** does share track with
  anything departing via **P3 or P4** — their curves genuinely cross — so
  one has to hold at the signal for the other.
- A train arriving into **any** road, though, can share the throat with a
  train departing via **P4** — P4's curve clears every other road's points
  before they reach theirs, so nothing about it is actually in the way.
- Two moves in the *same* direction always conflict, no matter the roads:
  they share the one running main that gets them there, so they're still
  strictly first-come-first-served — and a train queued behind another that
  is still waiting for a road cannot be signalled past it at all, whatever
  road you offer it: it is on the same running line, behind it.
  The realistic stations are the exception to the first part:
  their throats are long enough that one train can be well clear of another's
  path while both are still inside one, so a second train the same way is let
  in as soon as the one ahead is past the track they actually share.
  A queue can run deeper than the approach is long — it only reaches 900 px
  off-stage, and a long rake fills half of that — so trains at the back of
  one stand off the end of the line, still in order and still their gap
  behind, and come on to it as room appears (`queueCapS`, `RY.posAt`).

The home signal reflects exactly this: it shows red while the road ahead is
unset, and turns green the instant a route clear of every current conflict is
set, whether that's an immediate assignment or one that had to wait its turn.

A through-running freight or non-stop only claims the far-side throat once it
is genuinely close to it, and holds there — showing **HELD** — if that
crossing check fails when it gets there, rather than reserving the far end for
its whole run across the station.

### Reading the station

Platforms are drawn to scale, so how long a train a road will take is something
you can see rather than memorise. Each face carries a **MAX** board at both ends,
tick marks along the coping at one-car intervals, and a ramped, chevroned end.
An island whose two faces are different lengths is visibly stepped. A through
road carries no platform at all — a hatched strip and lineside boards say so
on the ground, positioned above or below the road depending on which end of
the station it's at (Selby Yard has one of each).

### Which trains stop

Not every service berths. Locals, expresses, InterCity sets and sleepers
**call** at the station and sit for their booked dwell. Freight and non-stop
expresses **run through** without stopping — you still have to give them a
road, and you are still scored on whether they pass on time.

Every train says which it is in three places: the label above it on the canvas
(`CALLS` or `RUNS THROUGH`, followed by the roads it can take), its row in the
Train Register, and the hint line when you select it. Freight is six cars long,
which is too long for any platform at most stations, so it ends up on a through
road by necessity rather than by rule — at a station with a six-car platform
it's just as free to run through there instead.

Sleepers are the six-car counterpart on the stopping side: a full-length
booked service rather than a train merely passing through. They only ever
turn up at a station with a platform long enough to hold one — currently
Northgate Junction's P1 and P2 — so most stations never see them at all.

### Scoring

- **Arrival** on time: 120 points, tapering off with each minute of delay.
- **Departure** on time: 75 points, judged against booked time plus dwell.
- **Non-stop pass**: 110 points.
- **Efficiency**: +40 for berthing a train on the shortest road that fits — so
  keep the long platforms clear for the InterCity sets and sleepers.
- **Full house**: +200 whenever every road at the station is occupied at once.
- **Combo**: consecutive punctual moves multiply everything up to ×1.96.
- A train held more than 8 minutes past its booked time is **cancelled**:
  −250 points and a strike. Three strikes ends the shift.

Traffic density rises every 68 seconds, adding InterCity sets and — where the
station can hold one — sleepers (shift 2), freight (shift 3) and non-stop
expresses (shift 4), while headways shorten from 16 seconds down to 5. Dusk
falls as the shift wears on.

## Rolling stock

A consist is a list of vehicles, each with its own length and kind, so a
locomotive really is a different vehicle from what it is hauling:

| Service   | Formation                          |
|-----------|------------------------------------|
| Local     | 3-car electric multiple unit       |
| Express   | 4-car electric multiple unit       |
| InterCity | electric locomotive + 4 coaches    |
| Sleeper   | electric locomotive + 5 coaches — only where a platform is long enough |
| Freight   | diesel locomotive + 5 wagons       |
| Non-stop  | 4-car high-speed unit              |

Everything is drawn in plan: what you see is the roof, the cantrail and the
sliver of bodyside that catches the light. Electric locomotives run with the
leading pantograph down and the trailing one up, wagons load as hoppers, tanks
or container flats, and the diesel carries radiator fans and exhaust on its hood.

### Movement

Trains run in off the main at line speed and are eased down to the station
restriction by service braking spread over a few hundred pixels, then roll to a
stand on a profile gentler than the brakes can actually manage so they never
arrive with speed still on. Headings come from a centred difference along the
path rather than the chord a vehicle happens to sit on, so stock turns
continuously through the throat instead of snapping between chord angles.

## Cab view

Click any train — on the map, or its row in the Train Register — and a cab
view opens in the top-left corner of the map: the line ahead from the
driver's seat of that train, live, for as long as it's in the scene. A cyan
ring on the map marks whose cab you're in.

It isn't a separate model. Every rail, sleeper, platform, canopy, signal,
mast and train in it is the same plan-view data the map is drawn from, stood
up in perspective from a camera in the leading cab — so it can't disagree
with the map, and it swings through a crossover exactly as the train's body
does on the map.

On a steam engine the boiler would hide most of the line ahead of the
footplate, so the camera rides up at the very front instead: over the buffer
beam, on the centre line, just above the top of the smokebox, with nothing of
the engine in front of the view.

- **Signals show their real aspect.** Approach a home signal you've been
  cleared past and it shows green; the starter at the end of your platform
  stands at red until you're allowed to leave. Signals for the other
  direction show you their backs. Each platform road's overhead-line masts
  are spaced so one stands at each of the starters on the road itself and
  carries it, so no mast ever stands between you and the signal you're
  reading.
- **The trains are modelled, not boxed.** Every vehicle is built to match
  what the map draws for it: multiple units with raked, streamlined cabs,
  doors and window rows; electric locomotives with warning-yellow cabs at
  both ends, machine-room grilles, and the leading pantograph down and the
  trailing one up; the diesel as a grey hood unit — radiator grilles, fan
  shrouds and an exhaust stack on the long hood, walkways and handrails
  down both sides, a fuel tank slung between three-axle trucks — with its
  warning-yellow cab riding high behind a short nose that tapers to the
  point the map draws, a snowplough pilot and ditch lights below it; and
  hoppers, tanks and container flats loaded exactly as on
  the map, down to the containers' colours. All of them run on bogies, with
  buffers, couplers and gangways where they belong.
- **The lamps are the map's lamps.** Both views draw them from one table
  (`RY.LAMPS` in `js/train.js`): a multiple unit's two headlamps and the
  marker between them, an electric locomotive's two and the one over its
  screen, the diesel's twin nose lights and ditch lights, tail lamps on
  whatever is last. White at the head of a train, red at its tail, dark
  in between.
- **The console** along the bottom gives your speed, a repeater of the next
  signal ahead, the road you're booked into and what the train is doing.
- **It gets dark with the shift**, and every train's headlamp beam and red
  tail glow are laid on the ground exactly as the map lays them: the same
  cone off the nose, lengthening with speed, and the same pool of red.

Trains held at a red signal — at the home signal, or a non-stop or freight
service waiting for the far throat — draw up 80 short of it rather than with
the nose at the post, so the signal they're waiting on is in the cab's
picture. At the far throat that's cut back if need be so a long train's tail
is never left in the throat it has just come through.

While it's open the map is drawn at 86% and sat on the bottom of the
stage, so the spare height gathers in one band across the top instead of
two thin letterbox strips. The window takes the top-left of that band,
reaching down over the map's boundary fence and open ground as far as the
first thing actually in play: a rail (with room for a train on it), a
signal, a through road's sign, or the station building. Every width is
tried and the one with the most picture is kept, always wide — between 2:1
and 2.4:1 — which, with the lens held to a fixed vertical angle, makes it a
wide-angle view of about 78–88° across. It never covers a train, a road or
a signal, and hiding it gives the map its full size back. On a window too
small to fit a useful picture there it folds down to its title, and says so.
`C`, or the button in its corner, hides and shows it; that's remembered
between visits. Clicking a train to ride it doesn't change how clicks work
otherwise — a waiting train is still selected for a road as before.

## Phones and tablets

The game lays itself out for the screen it's on:

- **Desktop and landscape tablets** keep the station on the left and the
  Train Register on the right, with the cab view over the top of the map.
- **Held upright** (a phone, or a tablet in portrait), the top bar, the
  station and the register stack. The station takes the full width with the
  cab view in a band across its top, and the readouts fold into two rows
  under the controls. On a tablet the register and the road buttons sit side
  by side.
- **A phone on its side** gets a slim top bar and a narrower panel, and the
  cab view docks at the top of the panel so the map keeps the whole stage.
- **The start menu and end-of-shift card scroll** when they're taller than
  the screen, so *Begin Shift* is always reachable.
- **Touch** works throughout: tap a train, then tap its road on the map or a
  road button. Trains are easier to hit with a finger on a small map, and
  taps register straight away.
- **The track is drawn for the screen it's on.** The station is baked into
  a picture once, at no more than twice the size it's shown at, and baked
  again if the size changes a lot, say when a phone is rotated. On a small
  screen the rails are drawn at least a visible width rather than to scale,
  which on a phone would make them a third of a pixel wide.

## Sound

Two voices, both synthesised at runtime — there are no audio files to ship, so
it still works straight off the filesystem.

- **Rolling stock.** A continuous bed of low rumble plus rail-joint clatter. Its
  level follows how much stock is actually moving, the filter opens up and the
  clatter quickens with speed, and it pans to wherever the traffic is. It fades
  to nothing while paused.
- **Horns.** A two-tone air horn, sounded when a service gets its road out of the
  platform and when a non-stop run passes the station. Freight gets a lower,
  longer note. Panned to the leading end of the train, and rate-limited so a busy
  throat never turns into a chorus.

The speaker button and slider in the top bar control the game's sound only —
nothing else on the machine. Settings persist between sessions. Browsers will not
start audio until you interact with the page, so sound begins at *Begin Shift*.

Sound stops the instant play does — pausing, a shift ending, or the tab going
into the background all suspend the audio engine directly rather than fading a
volume knob that depends on an animation frame which may not run again (a
hidden tab throttles or halts `requestAnimationFrame` entirely, so anything
relying on "next frame" to quiet down can be left playing to an empty room).
A horn already sounding is cut with everything else, not left to finish.

## Controls

| Key           | Action              |
|---------------|---------------------|
| `1`–`5`       | assign selected train to a road |
| `Space`       | pause / resume      |
| `Esc`         | deselect            |
| `M`           | mute / unmute       |
| `C`           | show / hide the cab view |
| `Q`           | quit the shift and go back to the main menu (asks first) |

**Quit** in the top bar does the same as `Q`: play is held while it asks,
*Keep playing* (or `Esc`) puts you back exactly where you were, and *Quit to
main menu* (or `Enter`) abandons the shift unscored and returns to the
station picker.

The top bar's **Elapsed** readout is real time on shift — not the station
clock, and not counting pauses — and the end-of-shift report gives it as
**Time played**, in minutes.

## Layout of the source

| File            | Contents |
|-----------------|----------|
| `js/audio.js`   | the Web Audio graph: rolling bed, air horn, mute and volume |
| `js/geom.js`    | the station roster, the layout generator that turns a road list into real geometry (including the yard, for a terminus, and the lead-and-branch throat for a realistic station), path building, arc-length maths, the precomputed throat crossing table, the platform<->yard shunt curve |
| `js/scene.js`   | the permanent way — ballast, sleepers, rails, platforms, the stabling yard, buildings — baked once to an offscreen canvas |
| `js/train.js`   | rolling stock: consists, movement physics, plan-view rendering |
| `js/steam.js`   | steam engines: their layout, the map drawing, the wheels and motion, and the smoke and steam |
| `js/cab.js`     | the cab view: the plan stood up in perspective from the leading cab, and the driver's console |
| `js/game.js`    | clock, interlocking, scoring, difficulty, HUD and input, and the terminus timetable scheduler |
