# 10 - Motion Extras

Everything you can add to a movement, with an example of each. These work on `bot`, not on `chassis`.

| Function | In short |
| --- | --- |
| [`.slowBefore(distance, speed)`](#slowbefore) | slow down near the target |
| [`.slowAfter(distance, speed)`](#slowafter) | slow down after moving this far |
| [`.after(distance, action)`](#after) | do something after moving this far |
| [`.before(distance, action)`](#before) | do something this close to the target |
| [`.afterMs(ms, action)`](#afterms) | do something after this much time |
| [`.then(action)`](#then) | do something when the movement ends |
| [`.collision(true, ms)`](#collision) | end the movement after pushing against something |
| [`.wait()`](#wait) | wait for the movement to finish |

Put them after any movement: `moveToPoint`, `moveToPose`, `turnToHeading`, `turnToPoint`, `swingToHeading`,
`swingToPoint`, `follow`, `pivot`, `driveUntil`, `profileDrive` and `profileTurn`. You can use as many as you like, in any
order.

**Distances are inches for driving and degrees for turning.** Speeds are 0 to 127.

## Slowing down

### slowBefore

Go no faster than this once the robot is this close to the target.

```cpp
// at most 50 speed for the last 12 inches
bot.moveToPoint(0, 48, 3000).slowBefore(12, 50);

// two steps: 70 at 24 inches left, then 30 at 8 inches left
bot.moveToPoint(0, 48, 3000).slowBefore(24, 70).slowBefore(8, 30);

// a turn: at most 40 speed for the last 30 degrees
bot.turnToHeading(90, 1500).slowBefore(30, 40);
```

### slowAfter

Go no faster than this once the robot has moved this far.

```cpp
// full speed for 30 inches, then at most 50
bot.moveToPoint(0, 48, 3000).slowAfter(30, 50);
```

Neither one speeds the robot up. They ease down to the new speed over about a tenth of a second instead of jumping to it.

## Doing things along the way

### after

Run something after the robot has moved this far.

```cpp
// start raising the lift 10 inches in
bot.moveToPoint(0, 48, 3000).after(10, [] { lift.moveTo(300); });

// more than one
bot.moveToPoint(0, 48, 3000)
    .after(5, [] { intake.move(127); })
    .after(30, [] { intake.stop(); });
```

### before

Run something once the robot is this close to the target.

```cpp
// close the clamp 4 inches before getting there
bot.moveToPoint(0, 48, 3000).before(4, [] { clamp.extend(); });
```

### afterMs

Run something this many milliseconds after the movement starts.

```cpp
bot.moveToPoint(0, 48, 3000).afterMs(500, [] { intake.move(127); });
```

### then

Run something when the movement ends, whether it got there, timed out or hit something.

```cpp
bot.moveToPoint(0, 48, 3000).then([] { clamp.extend(); });
```

You can only use one `then` per movement.

### Rules for actions

- **Don't wait or delay inside an action.** It would freeze every mechanism. Start things and let them run.
- If the movement ends early, any `after`, `before` or `afterMs` that hasn't run yet runs at the end, so a mechanism isn't left
  behind. Only `bot.cancel()` skips them.
- A movement started inside an action runs next, before the rest of the auton.

## Collision

End the movement once the robot has pushed against something for this long without its position changing. It keeps pushing
until then, which squares it up. It's off unless you turn it on.

```cpp
// drive into the wall, push for 300 ms, then go on
bot.moveToPoint(0, 60, 3000).collision(true, 300);
bot.waitUntilDone();
if (bot.collided()) bot.setPose(0, 55, 0); // where the robot is when it's flat against the wall
```

`bot.collided()` is true if the last movement ended this way. Aim a few inches past the wall, so the robot is still
pushing when it gets there. The [guide](../guide.md#collision) explains how it decides.

## Waiting

A new movement always waits for the one before it, so most autons don't need any of these. Use them when something other
than a movement has to wait.

### wait

```cpp
bot.moveToPoint(0, 48, 3000).wait(); // the next line runs once it's there
clamp.extend();
```

### waitUntilDone and waitUntil

```cpp
bot.moveToPoint(0, 48, 3000);
bot.waitUntil(20); // go on after 20 inches
intake.move(127);
bot.waitUntilDone(); // go on once it's finished
clamp.extend();
```

### endMotion and cancel

```cpp
bot.moveToPoint(0, 48, 3000);
bot.waitUntil(20);
bot.endMotion(); // end this movement early. Its leftover actions still run
```

`bot.cancel()` also ends it, but skips its leftover actions and drops any movements waiting to start.

## Extra movements

These aren't in LemLib. They take the same extras.

```cpp
// drive forward until the distance sensor reads 4 inches. Use a negative speed to go backwards
bot.driveUntil(frontSensor, 4, 2000, 50);

// drive or turn with smooth acceleration
bot.profileDrive(36, 2500);
bot.profileTurn(90, 1200);
```

### Pivot around a goal

`pivot` moves the robot around a goal it's already touching, to the goal's next face. It keeps pushing into the goal the
whole time while it turns to the new heading.

```cpp
bot.moveToPoint(0, 24, 2000).collision(true, 200); // drive into the goal
bot.pivot(60, 2000); // go around to the face where the robot points at 60 degrees
```

The heading is the way the robot faces when it's flat on the next face. On a goal with 6 sides, each face is 60 degrees
from the last. On one with 4 sides, it's 90. A clockwise turn also goes clockwise around the goal.

```cpp
bot.pivot(60, 2000, {.push = 45}); // push harder, if it comes off the goal
bot.pivot(60, 2000, {.push = 25, .maxSpeed = 75}); // push less and turn harder, if it gets stuck
bot.pivot(60, 2000, {.forwards = false}); // the back of the robot is touching the goal
```

**What the robot needs:**

- **Wheels that roll sideways,** like omni wheels. The robot slides sideways around the goal, so traction wheels fight it.
- **Something that keeps the goal centered,** like a V-shaped aligner. With a flat front, the goal can slide off to one
  side.
- **A sideways tracking wheel,** if you want the position to stay right. Without one, odometry can't see the slide, so call
  `bot.setPose(x, y, heading)` once the pivot is done.

If it goes past the face, raise `bot.settings.turnKD` or lower `maxSpeed`.

## Mirroring

Write an auton for one side and run it on the other. x and heading are flipped for everything.

```cpp
bot.mirror(true); // before setPose
bot.setPose(24, 0, 90);
bot.moveToPoint(48, 24, 2000); // really drives to (-48, 24)
```

## All together

```cpp
bot.setPose(0, 0, 0);
bot.moveToPoint(0, 48, 3000)
    .after(5, [] { intake.move(127); })
    .slowBefore(12, 50)
    .before(4, [] { clamp.extend(); })
    .then([] { intake.stop(); });
bot.turnToHeading(90, 1000).slowBefore(20, 40);
bot.moveToPoint(40, 48, 2500).collision(true, 300);
bot.waitUntilDone();
```
