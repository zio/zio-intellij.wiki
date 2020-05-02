#### `.as`/`.orElseFail`

The following can be simplified to `.as`:

```scala
a.map(_ => b) -> a.as(b)
```

Similarly, `.mapError` can be simplified to `.orElseFail`:

```scala
a.mapError(_ => b) -> a.asError(b)
```

#### `.bimap`

A combination of `.map` followedBy `.mapError`/`.orElseFail` (or vice-versa) can be simplified to using `.bimap`:

```scala
x.map(a).mapError(b) -> x.bimap(b, a)
```

#### `.foreach`/`.foreachPar`/`.foreachParN`

ZIO's `.collectAll` (and its variations) followed by a `.map` can be simplified to the following:

```scala
ZIO.collectAll(xs.map(f))        -> ZIO.foreach(xs)(f)
ZIO.collectAllPar(xs.map(f))     -> ZIO.foreachPar(xs)(f)
ZIO.collectAllParN(n)(xs.map(f)) -> ZIO.foreachParN(n)(xs)(f)
```

#### `.ignore`

Catching errors followed by mapping to `ZIO.unit` can be simplified using `.ignore`:

```scala
x.catchAll(_ => ZIO.unit)                   -> x.ignore
x.foldCause(_ => (), _ => ())               -> x.ignore
x.foldCauseM(_ => ZIO.unit, _ => ZIO.unit)  -> x.ignore
```

#### `.delay`

Explicit calls to `ZIO.sleep` can be simplified using `.delay`:

```scala
ZIO.sleep(duration) *> putStrLn("...")            -> putStrLn("").delay(duration)
ZIO.sleep(duration).flatMap(_ => putStrLn("...")) -> putStrLn("").delay(duration)
```

#### `ZIO.some`/`ZIO.none`

```scala
ZIO.succeed(None)    -> ZIO.none
ZIO.succeed(Some(a)) -> ZIO.some(a)
```

### The `.tap` family

The `.tap` functions allow "peeking" into the output/error values without changing them. The following expressions can be simplified using `.tap`/`.tapError`:

```scala
// single argument is simplified to a direct function call
effect.flatMap(a => f(a).as(a)) -> effect.tap(f)

// if any other arguments are passed, the call remains unchanged:
effect.flatMap(a => f(a, 42).as(a)) -> effect.tap(a => f(a, 42))

// calling a value without arguments:
effect.flatMap(a => b.as(a)) -> effect.tap(_ => b)

// a method call on a value preserves the explicit argument:
effect.flatMap(a => logger.log(a).as(a)) -> effect.tap(a => logger.log(a))
```

In the case of either `.tap` followed by `.tapError` or vice-versa, they're replaced with `.tapBoth` unchanged:

```scala
effect.tap(x => f(x)).tapError(t => logger.log(t)) -> effect.tapBoth(t => logger.log(t), x => f(x))
effect.tapError(t => logger.log(t)).tap(x => f(x)) -> effect.tapBoth(t => logger.log(t), x => f(x))
```

In addition, a chain of `.catchAll` followed by failing with `ZIO.fail` can be simplified with `.tapError`:

```scala
effect.catchAll(ex => log.logError(ex) *> ZIO.fail(ex)) -> effect.tapError(ex => log.logError(ex))
```

#### `.unit`

Mapping and discarding a value using `()` can be simplified to `.unit`:

```scala
x *> ZIO.unit  -> x.unit
x.as(())       -> x.unit
x.map(_ => ()) -> x.unit
```

#### `.when`

The following condition can be simplified using `.when`:

```scala
if (someCond) x else IO.unit -> x.when(someCond)
```