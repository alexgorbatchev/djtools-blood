# DJTools for Blood

Portable DJ collection records and Engine DJ performance codecs. Based on the MIT-licensed [Go DJTools v0.4.0](https://github.com/alexgorbatchev/djtools/tree/234abf628417f61bc0393760e94dbbb758c5888a) used by Engine CLI v2.12.2 and the [Rust DJTools baseline](https://github.com/alexgorbatchev/djtools-rust/tree/bf1fa6210e1eaddb1bff43a852b0efaa6a0147d1) used by the cue library.

The `djtools` namespace exposes `decode_saved_performance`, `encode_saved_markers`, `set_saved_hot_cue`, `clear_saved_hot_cue`, the native beat-grid codecs, and Engine key conversion. Marker positions and lengths are in seconds. Saved slots are one-based and beat indices are zero-based relative to each grid. An unset main cue is distinct from a cue at zero. Marker updates keep adjacent native slots, alpha and main-cue history. Qt blobs are bounded and checked during decode.

`Library` models portable tracks, nested playlists and artwork. At this revision, applications use `engine_library` directly for native database operations. The format adapters are in development.

Check with Blood 0.0.25 using `just setup` and `just check`. Tests use generated data, including byte-for-byte uncompressed cue payloads and raw loop payloads from the released Go package. Native Blood source coverage is unmeasured.

[MIT](LICENSE).
