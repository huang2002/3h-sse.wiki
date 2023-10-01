# common

```ts
/**
 * Type of HTTP headers.
 */
type HTTPHeaders = Record<string, string>;

/**
 * Default HTTP headers used in server-sent events.
 * @default
 * ```txt
 * Connection: keep-alive
 * Cache-Control: no-store
 * Content-Type: text/event-stream
 * ```
 */
const defaultHeaders: HTTPHeaders;

/**
 * Default pinging text.
 * @default 'ping'
 */
let defaultPingText: string;

/**
 * Default pinging interval. (in milliseconds)
 * @default 20_000
 */
let defaultPingInterval: number;

/**
 * Placeholder for null timer identity.
 */
const NULL_TIMER_ID: {};

/**
 * Type of backend initializers.
 */
type BackendInitializer = () => (void | Promise<void>);

/**
 * Type of backend senders.
 */
type BackendSender = (content: string) => (void | Promise<void>);

/**
 * Type of backend adaptors.
 */
interface BackendAdaptor {
    initialize: BackendInitializer;
    send: BackendSender;
}
```
