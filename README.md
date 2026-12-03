# HelloWorld!

A simple text-based narrative console game developed in C++. Guide a tiny, newly awakened program through a short story, making choices that shape its fate. Random dice rolls can determine the outcomes of events, introducing an element of chance and unpredictability to gameplay.

## Custom Event System

Implemented a generic, type-safe event system in C++ to enable decoupled communication between gameplay components without requiring direct dependencies between publishers and subscribers.

- **RAII Subscription Tokens:** `Subscribe` returns a move-only `Subscription` token. Destroying or explicitly resetting the token automatically unsubscribes the associated listener.
- **Smart Pointer:** Stores callbacks in shared slots using `std::shared_ptr`, while subscription tokens hold `std::weak_ptr` references to manage listener lifetimes and prevent dangling references.
- **Safe Event Dispatching:** `Publish` iterates over a snapshot of the listener collection, allowing callbacks to subscribe or unsubscribe listeners during dispatch without invalidating the active iteration.
- **Deferred Cleanup:** Inactive slots are skipped during dispatch and removed from the main listener collection after publishing, keeping listener management safe and efficient.
- **Variadic Templates:** Uses `Event<Args...>` to support events with different argument types. More generic and reusable.

## Build

Open `HelloWorld!.sln` in Visual Studio and build. No external dependencies are required beyond the standard C++ library.

Then run `.\x64\Release\HelloWorld!.exe` (default Release output; modify if different output directory).
