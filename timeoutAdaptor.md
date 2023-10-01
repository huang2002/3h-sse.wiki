# timeoutAdaptor

```ts
/**
 * Type of timeout adaptors.
 */
interface TimeoutAdaptor<TimerId> {
    setTimeout(callback: () => void, timeout: number): TimerId;
    clearTimeout(identity: TimerId): void;
}

/**
 * Default timeout adaptor.
 * @default
 * ```js
 * // builtin `setTimeout` & `clearTimeout`
 * { setTimeout, clearTimeout }
 * ```
 */
let defaultTimeoutAdaptor: TimeoutAdaptor<any>;
```
