### Introduction
The current sample project for Frost DKG has three services: API Service, Node Service, and Messenger Service. The aim of the project is to upgrade it to a CLI tool for key generation and resharing, which can be used by the SSV community and other blockchain communities.

### Objectives
1. Removal of Messenger Service
2. Addition of P2P communication between nodes
3. Conversion of API Service to CLI client
4. Addition of persistent storage
5. Operator registry for assigning indices to operator nodes

### Proposed Changes

**Removal of Messenger Service:** The Messenger Service will be removed as it was only used for emulating a P2P network. Instead, P2P communication between nodes will be added, which will allow the nodes to communicate directly with each other.

**P2P communication between nodes:** The nodes will communicate with each other through a P2P network, enabling them to exchange messages and data. This will make the system more efficient and reduce the reliance on the Messenger Service.

**Conversion of API Service to CLI client:** The API Service will be converted to a CLI client, allowing users to initiate key generation and resharing operations from the command line. This will make the tool more accessible and user-friendly.

**Addition of persistent storage:** A persistent storage will be added to the system to store the generated keys and other data. This will ensure that the keys and data are not lost if the system is restarted.

> Storage Options:
> BadgerDB: https://github.com/dgraph-io/badger

**Operator registry:** An operator registry will be added to the system to assign indices to all operator nodes. This will ensure that each node has a unique identifier and will allow the nodes to communicate effectively with each other.

> Note: Instead of relying on a centralized operator registry (which will be the storage), indices can be assigned using a distributed indexing assignment algorithm. The drawback of such an approach will be that it might take lot of time to setup the network.

**Conclusion:**
The proposed changes to the Frost DKG sample project will greatly enhance its functionality and make it more accessible to the SSV community and other blockchain communities. By removing the Messenger Service and adding P2P communication, persistent storage, and an operator registry, the system will be more efficient and user-friendly. The conversion of the API Service to a CLI client will make the tool easier to use, and the addition of persistent storage will ensure that the keys and data are not lost if the system is restarted.