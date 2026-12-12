# 64-byte word layout

Hyperion and the QRVM use 64-byte words. The library's inline assembly follows that layout, and a few APIs differ from their Ethereum counterparts as a result. This note is for anyone porting code that was written against the 32-byte versions.

## Removed: `Arrays.unsafeAccess` for `uint256[]` and `bytes32[]` storage arrays

`Arrays.unsafeAccess(uint256[] storage, uint256)` and `Arrays.unsafeAccess(bytes32[] storage, uint256)` are not provided.

Hyperion stores two 32-byte elements in each storage slot. These functions returned a `StorageSlot.Uint256Slot` or `StorageSlot.Bytes32Slot` pointer, and a storage pointer can only address the element in the lower half of a slot, so no implementation can return the right location for every index.

Decision (2026-11-16): keep them removed rather than replace them with functions that return the value. A replacement would not be source-compatible with `arr.unsafeAccess(i).value` either, would cover reads only, and would add API that differs from the original under the same name. Code that used these overloads fails to compile and should use `arr[i]`.

If unchecked access to packed arrays is needed later, add it under explicit names such as `unsafeRead` and `unsafeWrite`; do not reuse `unsafeAccess`.

Unaffected: `unsafeAccess` for `address[]`, `bytes[]` and `string[]` storage arrays (one element per slot), every `unsafeMemoryAccess` overload, `unsafeSetLength`, and the sorted-array searches (`lowerBound`, `upperBound`, `findUpperBound`), which read packed elements internally.

## Storage slots as `bytes64`

A storage key is 512 bits wide and the chain keys storage by all of them: two slots that differ only above bit 255 are two entries. `StorageSlot` and `SlotDerivation` take and return that key as a `bytes64`, so `bytes64(uint512(n))` is slot `n`.

Derived slots match the layout of the Hyperion 0.4.0 compiler for mappings and dynamic arrays: `keccak512(h(k) . p)` and `keccak512(p)`, with keys and slot numbers hashed as 64-byte words and all 64 bytes of the hash used as the slot. The same holds for the `p` of a nested mapping or array.

`SlotDerivation.erc7201Slot(namespace)` is `keccak512(abi.encode(uint512(keccak512(bytes(namespace))) - 1)) & ~bytes64(uint512(0xff))`.

`SlotDerivation.offset(slot, pos)` moves by whole slots. For an array of 32-byte elements, slot `pos` holds elements `2 * pos` and `2 * pos + 1`.

Before Hyperion 0.4.0 these libraries used `bytes32` slots and Keccak-256. A contract that kept such a slot in a `bytes32` no longer compiles against them, and one compiled with 0.4.0 reads and writes other slots than the same source compiled before. See "Hyperion 0.4.0" below.

## Math

`Math.mul512` and `Math.add512` still return the result as two 256-bit halves. `Math.mulDiv` reverts with `Panic(uint512)` code `0x12` for a zero denominator and `0x11` when the result does not fit in 256 bits.

## Panic

`Panic.panic(code)` reverts with the same data as a compiler-generated panic: selector `0x137f82bd` (the first four bytes of the Keccak-512 hash of `Panic(uint512)`) followed by the code as one 64-byte word. With compilers before 0.4.0 the selector was `0xdf75fb3b`.

## Hyperion 0.4.0: Keccak-512 selectors, topics and storage

The library needs Hyperion 0.4.0 or later, the compiler line of go-qrl v0.4.0 (QRL v2.0 RC1 testnet onwards). That release derives these with Keccak-512 where earlier ones used Keccak-256:

- **Function and error selectors** are the first four bytes of the Keccak-512 hash of the signature. Every selector differs from the one an earlier compiler gave the same function, and so does every `type(I).interfaceId`. Use the member `selector`, or `keccak512`; `bytes4(keccak256("f(uint256)"))` compiles to a selector no function has.
- **Event topics** are the whole 64-byte Keccak-512 hash, and an event's `selector` is a `bytes64`. A token compiled with an earlier compiler emits `Transfer` under a topic that current wallets, explorers and `@theqrl/web3` do not look for.
- **Storage slots** of mapping values and dynamic array data are Keccak-512 hashes (see "Storage slots as `bytes64`").

A contract deployed from an earlier build of this library keeps working at its address but speaks the old selectors and topics; it is not upgraded by recompiling its callers. Redeploy it from a 0.4.0 build.

The library's sources changed in `Panic` (the selector), `SlotDerivation`, `StorageSlot` and the slot helpers in `Arrays`. The token contracts and interfaces are unchanged in source; their compiled selectors, topics, interface IDs and storage layout all change with the compiler.

## Ethereum standards keep their names

Standards that have no SQRC identifier are named as the Hyperion documentation names them, by their ERC or EIP number. The `ZRC` prefix used before is gone:

| Before | Now |
|---|---|
| `utils/introspection/ZRC165.hyp`, `ZRC165` | `utils/introspection/ERC165.hyp`, `ERC165` |
| `utils/introspection/IZRC165.hyp`, `interfaces/IZRC165.hyp`, `IZRC165` | `utils/introspection/IERC165.hyp`, `interfaces/IERC165.hyp`, `IERC165` |
| `interfaces/IZRC4906.hyp`, `IZRC4906` | `interfaces/IERC4906.hyp`, `IERC4906` |
| `interfaces/draft-IZRC6093.hyp` | `interfaces/draft-IERC6093.hyp` |
| `SlotDerivation.zrc7201Slot` | `SlotDerivation.erc7201Slot` |

Only names and import paths change. The token standards keep their SQRC names (`SQRCTF1`, `SQRCTN1`, `SQRCTB1`).

The name says which standard a contract follows, not that its values equal Ethereum's: interface identifiers and the ERC-7201 slot of a namespace are computed with Keccak-512 here and differ from the ones the same source has on Ethereum.

## Tests

`npm run test:vm` runs `test/vm/*.t.hyp` in go-qrl's VM and `npm run test:hyptest` runs them as Hyperion semantic tests in qrvmone, each on the legacy and IR pipelines. See the header of `scripts/test-vm.js` and `scripts/test-hyptest.js` for the environment variables they need.
