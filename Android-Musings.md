# Open Questions

## Is `LaunchedEffect` a Code Smell?

`LaunchedEffect` is a way to handle certain [side-effects](https://developer.android.com/develop/ui/compose/side-effects) in Compose. But we know that [Composables should *ideally* be side-effect free](https://developer.android.com/develop/ui/compose/mental-model). Therefore seeing `LaunchedEffect` in a PR should naturally raise some concern.

### When to use `LaunchedEffect`?

### When not to use `LaunchedEffect`?