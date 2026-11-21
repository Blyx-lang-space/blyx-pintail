## Measure turnover between two weight snapshots

Returns [largest drift index, absolute asset drift, one-way turnover, excess over the budget]. Inputs are aligned historical or hypothetical weights, including cash if applicable. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `pintail-demo.blyx`.
2. Type `blyx-pintail-demo` and select **Pintail — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
0
0.25
0.25
0.125
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-pintail)
