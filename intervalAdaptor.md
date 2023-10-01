# intervalAdaptor

```ts
/**
 * Type of interval adaptors.
 */
interface IntervalAdaptor<TimerId> {
    setInterval(callback: () => void, interval: number): TimerId;
    clearInterval(identity: TimerId): void;
}

/**
 * Default interval adaptor.
 * @default
 * ```js
 * // builtin `setInterval` & `clearInterval`
 * { setInterval, clearInterval }
 * ```
 */
let defaultIntervalAdaptor: IntervalAdaptor<any>;
```
