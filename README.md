# daisy-perf-test

A basic Vue 3 app to test CSS selector performance degredation in daisyui

## Running

1. Install dependencies with `bun install`/`npm install`
2. Start dev server with `bun run --bun dev`/`npm run dev`
3. Follow the displayed instructions to perform the test

## Results

My test results can be found at [results/](results/)

We use the total for all selectors time as the benchmark, shuffling a list of 100 cards.

| Version          | Time   | Diff (ms) | Diff %   |
| ---------------- | ------ | --------- | -------- |
| 5.0.0 (baseline) | 7.259  | 0         | 0.00%    |
| 5.0.25           | 7.489  | + 0.23    | + 3.17%  |
| 5.0.28           | 7.905  | + 0.646   | + 8.90%  |
| 5.0.29           | 7.669  | + 0.41    | + 5.65%  |
| 5.0.30           | 9.287  | + 2.028   | + 27.94% |
| 5.0.31           | 9.67   | + 2.411   | + 33.21% |
| 5.0.32           | 12.401 | + 5.142   | + 70.84% |
| 5.0.35           | 12.022 | + 4.763   | + 65.62% |
| 5.0.55           | 12.651 | + 5.392   | + 74.28% |
| 5.1.0            | 12.433 | + 5.174   | + 71.28% |
| 5.4.3            | 12.599 | + 5.34    | + 73.56% |
