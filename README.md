<img src="assets/logo.png" width="88" height="88" alt="A silver Arctic tern banks back towards its forked tail.">

# Blyx Backtest

A walk-forward evaluation framework for single-series forecasts, written in Blyx. Plan chronological training and test windows, leave a gap for delayed labels, and compare your forecasts with last-value and training-mean baselines on identical observations.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-backtest](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-backtest.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-backtest)

## Editor extension

Install **RahulChaube.blyx-backtest** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-backtest-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/backtest#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-backtest-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-backtest-starter-0.1.0.zip)

## Try it

Install Blyx 0.2.1, Rust 1.85 or later and a host linker. From this repository, run:

```sh
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

For demand `[10, 20, 30, 40, 50, 60, 70, 80]`, start with three observations, leave a one-observation gap and evaluate the following two. Advance two observations for the next fold. With a rolling training window of two, the four scored observations give last-value MAE of **25**, training-mean MAE of **30**, and MAE of **5** for the supplied model forecasts.

## Use it in a project

From the directory containing your entry file:

```sh
git clone --depth 1 --branch v0.1.1 https://github.com/Rahulchaube1/blyx-backtest.git vendor/backtest
```

```blyx
use vendor::backtest::backtest;

fn main() {
    let y = [10, 20, 30, 40, 50, 60, 70, 80];
    let scores = bt_baselines(y, 3, 2, 1, 2);
    println!(at(scores, 1));
}
```

Save this as `main.blyx` and run `blyxc native-run main.blyx`. The result is `25`.

## Fold and scoring contracts

| Function | Result |
| --- | --- |
| `bt_fold_count(n, initial, horizon, gap)` | Number of complete test folds. Returns 0 if the history is too short and -1 for invalid parameters. |
| `bt_fold(n, initial, horizon, gap, window, fold)` | `[train_start, train_end, test_start, test_end]` for the zero-based fold. Ends are exclusive. |
| `bt_baselines(series, initial, horizon, gap, window)` | `[scored_rows, last_value_MAE, training_mean_MAE]`. Each baseline makes its entire horizon forecast using only that fold’s training window. |
| `bt_score(series, forecasts, initial, horizon, gap)` | `[scored_rows, MAE, mean_signed_error]` for your forecasts, packed in test-fold order. A positive signed error means overprediction. |

`initial` and `horizon` must be positive. A nonnegative `gap` counts observations between the end of training and the first test point. Set `window` to zero for expanding training, or a positive value to cap it at that many observations. A trailing partial test horizon is excluded. Test folds are contiguous and disjoint. Vector results are empty for invalid inputs, nonfinite values or arithmetic overflow, and when there are no complete folds to score.

For the example, the first fold trains on positions 1 and 2, skips position 3 and scores positions 4 and 5. The next fold trains on 3 and 4, skips 5 and scores 6 and 7. Earlier observations may enter a later training window when they become available. The baseline runner updates its training sum as the window moves and uses a single chronological pass after validating the series.

The caller orders the series by time and chooses a gap that reflects actual data availability. For custom models, fit feature transformations and train on each fold’s training data before predicting the test horizon. The scorer can align submitted predictions and measure their errors. Only the model pipeline can establish what data went into those predictions.

[Blyx ecosystem](https://www.blyx-lang.space/packages) · [Blyx compiler](https://github.com/Rahulchaube1/blyxxxx/releases/tag/v0.2.1)

## Contribute

Run the documented tests, then open a pull request with a small input that reproduces the behavior you want to change. Include the expected result and your Blyx compiler version. [Package issues](https://github.com/Rahulchaube1/blyx-backtest/issues) · [Ecosystem catalog](https://www.blyx-lang.space/packages)

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/backtest/verify_install.blyx
```

On success it prints `backtest: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 17 checks from your own Blyx test program, import `vendor::backtest::verification` and call `backtest_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `backtest_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::backtest::batch` and call `backtest_batch_record(row)` to apply `bt_fold` to one tab-separated record. The columns, in order, are `n`, `initial`, `horizon`, `gap`, `window`, `fold`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/backtest/batch_cli.blyx -- vendor/backtest/batch_sample.tsv` from the extracted Nest package. The first line must match `backtest_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `n, initial, horizon, gap, window, fold`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `backtest_bind_columns(header)` once and pass the result to `backtest_bound_record(binding, row)` from `vendor::backtest::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/backtest/batch_cli.blyx -- vendor/backtest/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
