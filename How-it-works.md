Java has two types of exceptions: checked and unchecked. If you want to throw a checked exception, you have to say so in your method signature. You're allowed to throw an unchecked exception whenever you want.

This fact is exploited by catching checked exceptions, wrapping them in unchecked exceptions, and rethrowing those unchecked exceptions. This is taken a step further by catching those unchecked exceptions and rethrowing the original checked exception.

````
class StreamBridge<T, X extends Throwable> implements ThrowingStream<T, X> {
    private static class BridgeException extends RuntimeException {
        public BridgeException(Throwable cause) {
            super(cause);
        }
    }

    private final Stream<T> delegate;
    private final Class<X> x;

    StreamBridge(Stream<T> delegate, Class<X> x) {
        this.delegate = delegate;
        this.x = x;
    }

    private <R> R launder(ThrowingSupplier<R, ? extends X> method) {
        try {
            return method.get();
        } catch(Throwable t) {
            if(x.isInstance(t)) {
                throw new BridgeException(t);
            } else {
                // we'll actually have to cast to Error / RuntimeException here
                // but let's just simplify this for succinctness
                throw t; 
            }
        }
    }

    @Override
    public ThrowingStream<T, X> filter(ThrowingPredicate<? super T, ? extends X> predicate) {
        return new StreamBridge<>(delegate.filter(t -> launder(() -> predicate.test(t)), x);
    }

    @Override
    public <R> ThrowingStream<R, X> map(ThrowingFunction<? super T, ? extends R, ? extends X> mapper) {
        return new StreamBridge<>(delegate.filter(t -> launder(() -> mapper.apply(t)), x);
    }

    private <R> R filterBridgeException(Supplier<R> method) throws X {
        try {
            return method.get();
        } catch(Throwable t) {
            if(t instanceof BridgeException) {
                throw x.cast(t.getCause());
            } else {
                // once again, we would need to cast to Error / RuntimeException
                throw t; 
            }
        }
    }

    @Override
    public <A, R> R collect(ThrowingCollector<? super T, A, R, ? extends X> collector) throws X {
        return filterBridgeException(() -> delegate.collect(collector));
    }
}
````

The two important methods here are `launder` and `filterBridgeException`. `launder` catches a checked exception and cleans it up by wrapping it in a `BridgeException`. `filterBridgeException` does the opposite: it catches `BridgeExceptions` and rethrows the original, generic exception.