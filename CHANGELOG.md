# Changelog

All notable changes to this crate are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `scripts/build_neutral_pkg.sh`: engine 名を含まない WebAssembly package を内容の hash の名前で作る (名前の変換と漏れの検査は ALICE-Physics の `scripts/neutral_pkg.py` と `scripts/neutral_leak_check.py`) `scripts/neutral_equivalence.mjs` が元の package と全 sample の bit 一致を確かめる
- CI: `wasm32-unknown-unknown` の `wasm` feature の build と clippy (preflight も同じ)
- `impact` module: `render_impact` と `ImpactVoice` (減衰する音と短い雑音から 1 回の衝撃音を計算する、音の data は使わない) `ImpactVoice::from_speed` は `ImpactMaterial` (`HardMetal` / `Soft`) と速度の変化から値を決める feature `wasm`: `renderImpact` / `renderImpactAtSpeed` 試験 `tests/analytic_impact.rs` (pitch を零交差で、音量を減衰の式で)、出力の bit は `tests/cross_target_bits.rs` で固定 長さは `MAX_IMPACT_SAMPLES` まで、pitch は sample rate の半分まで、`f32` に入らない sample を含むものは空を返す

### Changed
- CI: 公開文の検査 (`scripts/public_text.sh` / `.github/workflows/public-text.yml` / `scripts/test_public_text.py`) を ALICE-Audit の版にそろえ、検査器の pin を ALICE-Law a5824065 に上げた 枝の最初の push はその push が新しく公開する commit だけを読む
- `alice-det-math` を rev 固定から `branch = "main"` + `version = "0.6"` に (rev 98fd884 から main までの差は関数ごとの識別子の表の追加だけで、算術は同じ `tests/cross_target_bits.rs` の pin は不変) 他の crate と同じ 1 つの det-math に解決する
- CI: wasm の job の wasmtime を v49.0.2 に固定し、配布物を SHA-256 (a4d6e9e3…、release の digest と手元の再計算で一致) で照合して retry 付きで取り、binary を cache する 配布元が落ち続けた時は同じ版の wasmtime-cli を crates.io から `cargo install --locked` で作る `wasmtime --version` が動かなければ fail (setup action は latest を選び、配布元の HTTP 504 で他の repository の job が落ちた) `scripts/preflight.sh` を生成器で生成し直した (main の版は公開文面の検査の step を含んでいなかった)

- **Breaking (2.0.0):** 出力の bit が変わる 超越関数と `f64` の max / clamp を全て `alice-det-math` 0.6.1 に通した (IIR の low / high / band-pass と EQ の peaking の係数設計の sin / cos / powf、FIR の窓関数付き sinc の sin / cos、FFT の回転因子の sin / cos、`Complex::magnitude` の hypot と `Complex::phase` の atan2、chorus の LFO の sin、`apply_gain_db` の powf、`soft_clip` の tanh、`gen_sine` の sin、`peak` の max、delay / reverb / chorus の feedback・mix、`pan_stereo` の pan、`hard_clip` の clamp) これで出力は全ての target (Linux・macOS・Windows・wasm32) で入力の bit だけで決まる 以前は platform の libm で、target によって最後の bit が違った 値の差は各関数の誤差 (≤ 1〜2 ulp) の範囲で、既存の試験 (114 件) は全て許容の中で通る
- **Breaking (2.0.0):** `hard_clip` の `threshold` が負 (下限 > 上限) でも panic しない (G2 の clamp: 上限が勝つ) 以前の `f64::clamp` は panic した delay / reverb / chorus の `feedback` / `mix` と `pan_stereo` の `pan` も同じ規則で NaN を境界にしない
- CI: 公開する文面の検査 (`Public text` workflow、`scripts/public_text.sh`) を追加 ALICE-Law の `scripts/public_text_check.py` を `.github/public-text-pin` の revision で取得し、SHA-256 が一致した時だけ使って、HEAD の全 tracked file (path と本文) と送った commit (message・追加行・追加 path) を読む 何も比較できなければ失敗する preflight でも走る

### Added

- `clippy.toml`: platform の超越関数 (`f64` / `f32` の sin、cos、tan、asin、acos、atan、atan2、sinh、cosh、tanh、exp、exp2、exp_m1、ln、ln_1p、log、log2、log10、powf、powi、cbrt、hypot、asinh、acosh、atanh) と max / min / clamp を禁止 (`cargo clippy --all-targets -- -D warnings` で検出、独立な参照値を platform の libm で計算する `tests/analytic_oracle.rs` だけは理由つきで許可)
- `tests/cross_target_bits.rs`: 全ての公開関数の出力の bit を固定入力 (crate 自身の LCG の noise と impulse、超越関数を使わない) で 41 件 pin (FNV-1a 64) 係数の設計は cutoff・Q・gain を掃引して、1 点では出ない最後の bit の差も pin に届くようにした CI の test job を Linux・macOS・Windows の matrix にし、debug と release で同じ pin を確かめる (preflight も同じ step) platform の sin / cos を戻すと bit が動く入力を 2 つ足した (55 tap の FIR と、lfo の最後の bit で delay が変わる depth の chorus、探索は試験の doc、aarch64 macOS で測定) 実行ごとに `pins compared: N` を出し、CI と preflight は N > 0 の行が無ければ失敗する
- 依存: `alice-det-math` 0.6.1 (git rev、`std`)
- CI: wasm32-wasip1 の lane (wasmtime で `tests/cross_target_bits.rs` を debug と release で実行) README の wasm32 での bit 一致の記述をこの lane が確かめる (preflight にも同じ step)
- CI: wasm32-wasip1 の lane と preflight は `CARGO_TARGET_WASM32_WASIP1_RUNNER=wasmtime` で cargo が今 build した test binary を実行する (`target/` から `find | head -1` で binary を選んでいたので、手元では古い binary が残っていると、src を壊しても古い binary の pin が通ることがあった)
