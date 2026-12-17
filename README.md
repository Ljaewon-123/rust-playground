# rust-playground

Rust 학습용 연습장.

## 규칙

- 주제 하나당 폴더 하나, 각 폴더는 독립된 cargo 프로젝트 (`cargo new <폴더명>`).
- 폴더명은 `번호-주제` 형식의 소문자 kebab-case (예: `01-hello`, `02-ownership`).
- 루트에 `Cargo.toml`을 두지 않는다 (워크스페이스 사용 안 함).
- `target/`은 커밋하지 않는다. 각 프로젝트의 `Cargo.lock`은 커밋한다.
- 커밋 전 `cargo fmt`, 가능하면 `cargo clippy`.
- 실험/연습용이므로 완성도보다 배운 점을 코드 주석으로 남긴다.
