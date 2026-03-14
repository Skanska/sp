_G.settings = {
    distance_before_move = 14,
    smoothing_far        = 0.20,
    smoothing_near       = 0.28,
    near_threshold       = 60,
    jitter_max           = 1.4,
    skip_chance          = 0.07,
    glide_decay          = 0.89,
    -- wrist tremor during deceleration glide. scales with current speed
    -- so it naturally fades as the cursor slows to a stop.
    glide_tremor         = 0.6,

    -- how far the bezier control point deviates perpendicular to the path
    -- higher = more dramatic curve/arc on approach
    curve_strength       = 0.7,

    -- how much previous velocity carries into the next frame
    -- 0 = no momentum, 0.45 = noticeable swing/overshoot feel
    momentum             = 0.60,

    -- independent per-axis noise to decouple X and Y tracking
    axis_noise           = 0.55,

    -- idle wander: how fast the drift angle rotates (radians/frame)
    wander_speed         = 0.04,
    wander_radius        = 0.35,
}

loadstring(game:HttpGet("https://raw.githubusercontent.com/Skanska/sp/refs/heads/main/SoundSpace.lua"))()
