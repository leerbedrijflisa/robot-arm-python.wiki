Iteration 1
-----------
* Any time the server responds with a message that is not following our protocol, we throw a `ProtocolError`.
* `robot_arm.speed` influences the time it takes for the server to respond. Still, we don't scale `robot_arm.timeout` with the speed, because the client has no way of knowing whether the speed is distributed linearly.
* For the colors, we use an enum instead of strings, because that's more idiomatic, i.e. more Python-y.
* We considered clamping the speed, but in the end decided not to because we don't know how we would clamp NaN. We now throw an `ValueError`.