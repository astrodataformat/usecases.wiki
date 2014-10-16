# Data format as an adapter/wrapper

([brian](https://github.com/brianthomas))

The user can create a data format instance which may serve as an adapter (e.g. translates calls from the API of the data format into the API of the wrapped instance). Wrapped instances may be REST services, SQL databases or applications which are realized in the same language as the data format.
