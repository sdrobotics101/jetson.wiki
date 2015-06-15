`NetworkClient` allows for connecting to the corresponding `NetworkServer` and exchanging packets continuously at 100 Hz.

## Usage

### Opening a Connection
A network connection to the server can be opened with the following:

```cpp
NetworkClient client;
client.open("127.0.0.1", 8888);
client.start();
```

The `NetworkClient` will continuously send an `M2NStandardPacket` to the server and continuously receive an `N2MStandardPacket` from the server.

### Sending Data
Data can be sent to the server by updating the values in the `M2NStandardPacket` using the set methods of the `M2NStandardPacket` class. For example, to add 1 to `pos_z`:

```cpp
client.get_m2n_standard_packet()->set_pos_z(client.get_m2n_standard_packet()->get_pos_z() + 1.0);
```

This is the only function call necessary to send data as the packet will automatically be sent every 10 ms.

### Receiving Data
Data can be received from the server by getting the values in the `N2MStandardPacket` using the get methods of the `N2MStandardPacket` class. For example, to get the value of `vel_x`:

```cpp
double vel_x = client.get_n2m_standard_packet()->get_vel_x();
```

### Closing a Connection
The network connection is automatically closed and cleaned up properly by the destructor `NetworkClient::~NetworkClient`.

## Floating Point vs. Integer
The `N2MStandardPacket` and `M2NStandardPacket` both take care of the conversion between floating point and integer automatically. The get and set methods use `double` as the data type for parameters and return values and all necessary conversions to `int32_t` and `uint32_t` are done by those methods.

The ranges of the variables in `N2MStandardPacket` and `M2NStandardPacket` are all 16-bit range to the left of the decimal point and 16-bit precision to the right of the decimal point.