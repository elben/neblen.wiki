# How the type checker works

At a high level, the type checker is similar to an interpreter: you go through the expression tree and calculate a type for each expression.

The environment of the type check includes the variable context and the type variable context:

  * `TEnv` - The mapping of regular variables to its type.
  * `Subst` - Short for "substitution," this maps /type/ variables to its
    type (which may be other type variables).

## Type schemes and polymorphism

The 'TEnv' data type actually maps to a 'TypeScheme'. Type schemes help us
deal with polymorphic types, especially in let-polymoprhism. For example:

```
(let [id (fn [x] x)
      u (id 3)
      v (id true)]
  ...)
```

In this example, the function `id` should work for both `u` and `v`, even
though `id` is instantiated twice with different types. To do this, we need
`id` to be typed as `id : ∀a. (-> a a)`. When the type checker reaches the
`u` binding, it should instantiate new type variables for `id` (say it
chooses the type variable `b`). Then the function application `(id 3)` is
type-checked, we get that instance of `id : (-> Int Int)`. When we
check `v`, we get a /new/ `id : (-> Bool Bool)`.

To simplify our code, we allow type schemes over types without any free type
variables: `∀. Int`.

## Unification

