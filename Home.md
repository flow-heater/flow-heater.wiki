# Welcome to fh-core

there is nothing but Todos/Ideas to see here, yet ;)

## TODOs/Ideas
- [x] use one struct in v8/runtime.rs for fh functionality
- [ ] tracing / logging: https://lib.rs/crates/tracing
- [ ] use tower services for ReqCmd and ProcessorCmd
- [ ] document the things
- [x] generalize channel handling with functions / macros (always same map_err's everywhere)
- [ ] ideas for authentication: https://lib.rs/crates/argonautica + https://lib.rs/crates/biscuit
- [ ] better http errors: https://lib.rs/crates/http-api-problem instead of FhHttpError
- [ ] backtraces + more information for errors
- [ ] introduce `AuditItem::Error`, which displays an error with as many information as possible
	- [ ] store the full generated Js code which is executed for each conversation?
- [ ] js runtime timeout cancelling
	```rust
	js_runtime.run_event_loop().await?;
	```
## Details:
- read this again: https://meh.schizofreni.co/2020-04-18/comfy-web-services-in-rust