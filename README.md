# wasm-llm-parser

Tiny Rust/WebAssembly helpers for extracting fenced code blocks, `<think>`/`<thought>` tag text, basic Markdown elements, and tracking JSON bracket balance across streamed text chunks.

## Build & Test

```sh
cargo check --all-targets
cargo test
wasm-pack build --target web
```

## API

### WebAssembly & Rust (`#[wasm_bindgen]`)

- `extract_code_blocks(input: &str) -> String` — concatenates the bodies of triple-backtick fenced code blocks, separated by blank lines.
- `parse_think_tags(input: &str) -> String` — collects lines between `<think>`/`<thought>` and `</think>`/`</thought>`.
- `stream::JsonBracketState` — `Balanced`, `UnclosedObject`, `UnclosedArray`, `Mismatched`, `UnclosedString`.
- `stream::StreamJsonValidator`
  - `new()` — creates a validator.
  - `feed_chunk(chunk: &str)` — advances bracket/string state across a text chunk.
  - `state() -> JsonBracketState` — returns the current outermost state.
  - `is_balanced() -> bool` — returns `true` when `state() == JsonBracketState::Balanced`.

```js
import init, {
  StreamJsonValidator,
  extract_code_blocks,
  parse_think_tags,
} from './pkg/wasm_llm_parser.js';

await init();

const stream = new StreamJsonValidator();
stream.feed_chunk('{"items": [1,');
stream.feed_chunk('2]}');
console.log(stream.is_balanced()); // true
stream.free();

console.log(extract_code_blocks('```js\nconsole.log(1)\n```'));
console.log(parse_think_tags('<think>\nstep 1\n</think>\nanswer'));
```

### Rust only (`wasm_llm_parser::markdown`)

These functions are exported from the Rust crate only (not `#[wasm_bindgen]`):

- `CodeBlock { pub language: String, pub content: String }`
- `MarkdownLink { pub text: String, pub url: String }`
- `parse_header(input: &str) -> (usize, String)`
- `strip_markdown_styling(input: &str) -> String`
- `extract_markdown_links(input: &str) -> Vec<MarkdownLink>`
- `extract_code_blocks_detailed(input: &str) -> Vec<CodeBlock>`

## Limitations

- `StreamJsonValidator` tracks bracket nesting and quotes only; **balanced brackets do not mean valid JSON**. It does not validate commas, keys, values, escape sequences, or UTF-8 byte boundaries. Parse the completed document with a real JSON parser before accepting it. An unmatched closing bracket or wrong nesting permanently marks the stream `Mismatched`.
- Markdown and tag helpers do simple line/character extraction, not full CommonMark or XML parsing. Sanitize output before rendering or executing it.

## License

[Apache License 2.0](LICENSE).
