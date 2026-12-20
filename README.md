# awesome-typescript

TypeScript resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [www.typescriptlang.org/docs/handbook/intro.html](https://www.typescriptlang.org/docs/handbook/intro.html)
- [www.typescriptlang.org/play](https://www.typescriptlang.org/play)
- [microsoft/TypeScript](https://github.com/microsoft/TypeScript)
- [DefinitelyTyped/DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped)

## Practical comparison

Represent loading, success and failure with a discriminated union. Add a fourth state and require exhaustive handling.

Compare optional fields with a union for impossible state combinations.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
