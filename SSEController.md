# SSEController

```ts
/**
 * Type of options of {@link SSEController}.
 */
interface SSEControllerOptions<BackendType extends BackendAdaptor, IntervalTimerId, TimeoutTimerId> {
    /**
     * Backend adaptor.
     * @default null
     */
    backend?: BackendType | null;
    /**
     * Text used in pinging.
     * @default defaultPingText
     */
    pingText?: string;
    /**
     * Pinging interval in milliseconds.
     * (Non-positive value disables automatic pinging.)
     * @default defaultPingInterval
     */
    pingInterval?: number;
    /**
     * When enabled, the pinging timer got reset
     * when any content is sent.
     * @default true
     */
    smartPing?: boolean;
    /**
     * Interval adaptor.
     * @default defaultIntervalAdaptor
     */
    intervalAdaptor?: IntervalAdaptor<IntervalTimerId>;
    /**
     * Timeout adaptor.
     * @default defaultTimeoutAdaptor
    */
    timeoutAdaptor?: TimeoutAdaptor<TimeoutTimerId>;
}

/**
 * Server-sent event controller class.
 */
class SSEController<BackendType extends BackendAdaptor = BackendAdaptor, IntervalTimerId = any, TimeoutTimerId = any> {

    /**
     * Constructor of {@link SSEController}.
     */
    constructor(options?: SSEControllerOptions<BackendType, IntervalTimerId, TimeoutTimerId>);

    /**
     * Backend adaptor.
     */
    backend: BackendType | null;

    /**
     * Text used in pinging.
    */
    pingText: string;

    /**
     * Pinging interval in milliseconds.
     * (Non-positive value disables automatic pinging.)
    */
    pingInterval: number;

    /**
     * When enabled, the pinging timer got reset
     * when any content is sent.
     */
    smartPing: boolean;

    /**
     * Interval adaptor.
     */
    intervalAdaptor: IntervalAdaptor<IntervalTimerId>;

    /**
     * Timeout adaptor.
     */
    timeoutAdaptor: TimeoutAdaptor<TimeoutTimerId>;

    /**
     * Interval timer identity.
     */
    protected _intervalTimerId: IntervalTimerId | (typeof NULL_TIMER_ID);

    /**
     * Timeout timer identity.
     */
    protected _timeoutTimerId: TimeoutTimerId | (typeof NULL_TIMER_ID);

    /**
     * Whether the SSE controller is running.
     */
    protected _isRunning: boolean;

    /**
     * Whether the SSE controller is running.
     */
    get isRunning(): boolean;

    /**
     * Check adaptor availability
     * and throw an error if adaptor is not available.
     */
    assertAdaptorAvailability(): void;

    /**
     * Initialize the controller.
     */
    initialize(): void;

    /**
     * Clear pinging timer(s).
     */
    clearTimer(): void;

    /**
     * Initialize pinging timer.
     */
    startTimer(): void;

    /**
     * Reset pinging timer(s).
     */
    resetTimer(): void;

    /**
     * Send specific content as-is.
     */
    sendVerbatim(content: string): void;

    /**
     * Send an event with optional data.
     */
    sendEvent(eventName: string, data?: string): void;

    /**
     * Send a ping message.
     */
    ping(): void;

    /**
     * Start the SSE controller.
     */
    start(): void;

    /**
     * Stop the SSE controller.
     */
    stop(): void;
}
```
