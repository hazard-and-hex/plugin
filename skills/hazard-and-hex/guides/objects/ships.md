# Objects: ships and docks

Read when you need steering, anchoring, rigging and ship weapons beyond the shared object words.

These words draw, beside the shared words in `describe_capabilities` (`objectWords`); each has its usual width x depth x height in feet, its traversal and its opacity. Omit `widthFeet`, `depthFeet`, `heightFeet`, `rotationDegrees`, `support`, `traversal` and `opacity` to save the usual size, rotation 0, ground (or liquid for "floats"), traversal and opacity. Explicit values win. Use these exact words or sized forms; aliases and state words need their own size, traversal and opacity.

- blocked opaque: mast 3x3x40, cannon 6x3x3, longboat 20x6x3 floats, dinghy 8x4x2 floats, canoe 15x3x1.5 floats, coral head 5x5x4
- blocked see_through: ship's wheel 4x3.5x5, winch 5x3.5x3.5, counterweight 2.5x2.5x2.5
- difficult see_through: anchor 4x3x0.5, grappling line 10x1.5x10, raft 15x10x3 floats, barrel raft 10x8x2.5 floats, luggage 3x2x2, coral rubble 5x5x1, crane 15x5x15, hoist 10x5x12
- normal see_through: floor grate 4x3x0.05, rotten boards 5x5x0.05, hanging chain 3.5x3.5x8
