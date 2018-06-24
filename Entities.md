
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Icons/SE_Controller.png) Storage Network Controller
#### Coordinates communication between storage network devices via the circuit network.
When connected to both a red and green network, power requests from one can be satisfied by the other.

***

![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Icons/SE_EnergyAcceptor.png) Storage Network Energy Buffer
#### Provides high frequency power, 162.9GHz, to storage network devices.
When in range of the electric grid, charges until full. When any device requests power for a transfer the buffer will provide that power, if possible, from its internal charge.

***

![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_ChestMk1.png) Storage Network Chest
#### Provides items to the storage network, and stores pushed items.
![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_ChestMk2.png) High Capacity Storage Network Chest
#### High capacity network storage.
Exposes its contents to the network, and receives items pushed into network. Can be marked as read-only which prevents the network from storing new items in the chest.

Read-only mode can be used to store the products of an assembler, without worrying about the chest being used to store random items.

***

![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_InterfaceChest.png) Storage Network Interface
#### Transfers items in or out of the storage network based on filters.
The interface chest can request from, and push items to, the storage network. When a filter is set via the GUI, the interface will request that item from the network.

If an item is added to the chest which does not match any filter, or causes the amount stored to exceed the request amount, that item is pushed to the network. When an item is pushed the network will locate an available storage chest and deposit the item there.

***

![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_ProviderChest.png) Storage Network Provider Interface
#### Requests items from the storage network, and passively provides them to the logistics network.
The provider interface behaves just like the interface chest, however stored items are also provided to the logistics network.

***

![](https://github.com/Nividica/FactorioStorageEnergistics/blob/master/Graphics/Entity/SE_RequesterChest.png) Storage Network Requester Chest
#### Requests items from the logistics network, and passively provides them to the storage network.
The requester chest requests items from the logistics network, and provides them to the storage network. It does not push its items into the network.