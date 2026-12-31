---
title: In Elixir, && gives back a value
date: 2026-12-30
topics: elixir
---
I was reading an introduction to Elixir and got stuck on two examples:

```elixir
nil && 13   # nil
true && 17  # 17
```

It turns out that `&&` hands back one of the two values. If the left side is `nil` or `false`, you get the left side. Otherwise you get the right side.

I asked Claude to explain, and it tested me with two more:

```elixir
5 && nil      # nil
0 && "hello"  # "hello"
```

I got both right. The second one is worth remembering: in Elixir only `nil` and `false` count as false, so `0` counts as true.

**Next:** when to use `and` instead of `&&`.
