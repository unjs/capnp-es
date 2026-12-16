# Playground

The `addressbook.capnp` schema and its generated JavaScript show how to use a
structured message. Follow the [local development setup](../CONTRIBUTING.md#local-development),
then run `pnpm build` from the repository root before running the example.

## Reading and writing messages in one buffer

A `Message` reads one frame, not a list of concatenated frames. If your transport
or file format keeps the lengths of the original frames, slice the combined
buffer at those boundaries and read each slice separately.

This example writes two address books to one buffer and keeps the lengths at the
point where it serializes them. Save it as `playground/round-trip.mjs` and run
`node playground/round-trip.mjs` from the repository root:

```js
import { Message } from "capnp-es";
import { AddressBook } from "./addressbook.js";

function writeAddressBook(name) {
  const message = new Message();
  const addressBook = message.initRoot(AddressBook);
  addressBook._initPeople(1).get(0).name = name;
  return new Uint8Array(message.toArrayBuffer());
}

const first = writeAddressBook("Ada");
const second = writeAddressBook("Grace");
const combined = new Uint8Array(first.byteLength + second.byteLength);
combined.set(first);
combined.set(second, first.byteLength);

const firstFrame = combined.subarray(0, first.byteLength);
const secondFrame = combined.subarray(first.byteLength);

for (const frame of [firstFrame, secondFrame]) {
  const message = new Message(frame, false);
  console.log(message.getRoot(AddressBook).people.get(0).name);
}
// Ada
// Grace
```

`toArrayBuffer()` writes unpacked data, so pass `false` as the second argument to
`new Message`. With `toPackedArrayBuffer()`, keep the packed lengths and use
`new Message(frame)` instead.
