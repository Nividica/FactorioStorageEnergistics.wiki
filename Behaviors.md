### Controller
When connected to both a red and green network, power requests from one can be satisfied by the other.

### Energy Buffer
When in range of the electric grid, charges until full. When any device requests power for a transfer the buffer will provide that power, if possible, from its internal charge.

### All Chests
When not connected to a network, these act like a regular chest.

### Storage Chest
Exposes its contents to the network, and receives items pushed into network. Can be marked as read-only which prevents the network from storing new items in the chest.

Read-only mode can be used to store the products of an assembler, without worrying about the chest being used to store random items.

### Interface Chest
The interface chest can request from, and push items to, the storage network. When a filter is set via the GUI, the interface will request that item from the network. If an item is added to the chest which does not match any filter, or causes the amount stored to exceed the request amount, that item is pushed to the network. When an item is pushed the network will locate an available storage chest and deposit the item there.

### Provider Interface Chest
The provider interface acts just as the interface chest, however stored items are also provided to the logistics network.

### Requester Chest
The requester chest requests items from the logistics network, and provides them to the storage network. It does not push its items into the network.