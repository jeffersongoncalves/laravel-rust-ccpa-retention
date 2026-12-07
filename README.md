![Laravel Rust CCPA Retention](banners/laravel-rust-ccpa-retention.png)

# Laravel Rust CCPA Retention

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-rust-ccpa-retention?style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-ccpa-retention/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-rust-ccpa-retention/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-rust-ccpa-retention/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-rust-ccpa-retention?style=flat-square)](LICENSE.md)

CCPA retention (Cal. Civ. Code §1798.100(a)(3): no longer than reasonably necessary) for [Laravel for Rust](https://laravel.com/rust). Personal information may be kept no longer than reasonably necessary for the disclosed purpose: this crate reads the retention period declared on each [laravel-rust-ccpa](https://github.com/jeffersongoncalves/laravel-rust-ccpa) field and, once it ends, anonymizes that column with the column's own strategy.

- **Per column:** `name` can expire after 1 year while `email` lasts 2.
- **`Keep` columns are nullified when their retention ends.** `Keep` only protects a column from erasure the subject asks for while a legal duty to store it lasts; that duty ends with the retention period.
- **Tombstones:** which column of which record was anonymized, without any personal data. Nothing is anonymized twice, and after a backup restore `ccpa:retention-reapply` erases the data that came back.

The work runs on the [laravel-rust-privacy](https://github.com/jeffersongoncalves/laravel-rust-privacy) engine.

Rust port of [jeffersongoncalves/laravel-ccpa-retention](https://github.com/jeffersongoncalves/laravel-ccpa-retention).

> Laravel for Rust is in beta (0.x). This crate follows it and may break with it until 1.0.
>
> This crate gives you tooling. It does not make you compliant on its own. Retention periods need legal review.

## Installation

```toml
[dependencies]
laravel-rust-ccpa = { git = "https://github.com/jeffersongoncalves/laravel-rust-ccpa" }
laravel-rust-ccpa-retention = { git = "https://github.com/jeffersongoncalves/laravel-rust-ccpa-retention" }
```

```rust
use laravel::time::ToSpan;
use laravel_rust_ccpa::{Field, CcpaServiceProvider, ModelSpec, Strategy};
use laravel_rust_ccpa_retention::CcpaRetentionServiceProvider;

Application::configure()
    .with_providers(|providers| {
        providers.add(CcpaServiceProvider::new().model(
            ModelSpec::new("Customer", "customers")
                .field(Field::new("name").anonymize(Strategy::Mask).retention(1.year()))
                .field(Field::new("email").anonymize(Strategy::Hash).retention(2.years()))
                .field(Field::new("tax_id").anonymize(Strategy::Keep).retention(5.years())), // nullified after 5 years
        ));
        providers.add(CcpaRetentionServiceProvider); // daily run + commands
    })
```

The period counts from the model's retention start column (`created_at` by default, change it with `ModelSpec::retention_start(column)`). Tombstones live in the engine's tables, added by its migrations.

## Usage

The provider schedules the retention daily. By hand:

```bash
your-app ccpa:retention --dry-run      # count what would be anonymized
your-app ccpa:retention
your-app ccpa:retention-reapply        # after restoring a backup
```

From code:

```rust
use laravel_rust_ccpa_retention::{reapply, run};

for row in run(false).await? {
    println!("{}.{} ({}): {}", row.model, row.column, row.retention, row.records);
}
reapply().await?; // columns re-anonymized
```

Both return `laravel::Result`: a failed query or a missing hash key (`CCPA_HASH_KEY` / `APP_KEY`) is an error, not a silent zero.

## Testing

```bash
cargo test
```

On Windows, run the database tests in Docker (`rust:1`); SQLite paths on `D:\` trip the test database.

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).
