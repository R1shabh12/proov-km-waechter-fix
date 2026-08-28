# What I checked, and what the agent got wrong

The system always reported 0% vehicle wear because it used integer division, rounding every distance under the service threshold down to zero.

## What the agent got wrong

Severely worn cars would never be flagged for maintenance, risking roadside breakdowns, expensive engine failures, and safety hazards.

## What I checked before I accepted its work
I replaced integer division with floating-point division and verified the fix with unit tests that correctly trigger warning flags at 80% wear.

## What the data actually said
The AI modified core service parameters and converted units incorrectly instead of fixing the underlying integer division logic.
