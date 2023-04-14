## Change log  

__v1.19.3__  

- add `paramsPathData` to route object of `addParamsPathListener`  

__v1.19.2__  

- add file load example with upload/download  

__v1.19.1__  

- optimize source   

__v1.19.0__  

- emit path stars `*` in `routeCallback` of `Subserver`  
- add `addParamsPathListener` to `Subserver`  
- update api provider example  

__v1.18.8__  

- add `addMethodPathListener` to `Subserver`  

__v1.18.7__  

- add `contentParsers` function map to extended server, await Promise return  

__v1.18.6__  

- change `onReadRequestBody` to Promise based return for async inheritance  
- `onReadRequestBody` in `XProtoSSChe` module is now `async` method  
- `middleware` processing in `XProtoSSChe` server will await Promise returns and break cycle on true  
- update apiprovider example to test middleware  
- `endResponse` in `XProtoSSChe` module is `async` method, supports non-string data and Promise await  

__v1.18.5__  

- add `readRequestOnError` boolean flag in `ProtoSSChe` server  
- add `middleware` array function list in `XProtoSSChe` extended server  

__v1.18.4__  

- fix asyncBuffer in `XProtoSSChe` grid of __async responses on `flushAsyncBuffer`  

__v1.18.3__  

- add `__dataJoin`, `__dataPrefix`, `__dataSuffix` to response of `XProtoSSChe` module on `endResponse` method  
- reformat source  

__v1.18.2__  

- update html server example  

__v1.18.1__  

- add api provider example  

__v1.18.0__  

- create pages docs  
- add examples folder  
- add html server loading example  

__v1.17.0__  

- implement `StartUp` and `ShutDown` of server  
- `index` autostarts  
- `ProtoSSChe` main module exports changed  

__v1.16.6__  

- add `MicroService` in `modules` d.ts  

__v1.16.5__  

- add `VirtualizationService` in `modules` d.ts  
- add `VirtualContainer` in `api` d.ts  
- update exports interface in d.ts  

__v1.16.4__  

- add `PropagationData` in `api` d.ts  

__v1.16.3__  

- add `PropagationService` in `modules` d.ts  

__v1.16.2__  

- add `FileUpload` in `api` d.ts  
- type numeric buffers in `ServerTypes`  

__v1.16.1__  

- add `ServiceEncasement` in `modules` d.ts  
- type the Cluster Body of `ClusterHead`, `WorkerThread`, `ChildProcess`  

__v1.16.0__  

- update `SocketController` d.ts  

__v1.15.9__  

- add `ChatConfig` interface to `api` d.ts  

__v1.15.8__  

- move `ChatStream` interface to separate d.ts  
- add `Video` and `Audio` stream interface to `api` d.ts  

__v1.15.7__  

- add `Premise` as asynchronous refutation to resolve failed promises of arguable materials  

__v1.15.6__  

- add `EVENTS` to `ChatControllerStatic` interface  
- add `EnvironmentTypes` to `api` d.ts  

__v1.15.5__  

- add `ChatController` stream interface  

__v1.15.4__  

- update `APIController`, `ChatController`, `SocketController` d.ts  
- update `ChatController` messaging structure  

__v1.15.3__  

- objectify types in `HTMLCache`, `HTMLParser`, `HTMLDomElement`  

__v1.15.2__  

- update `ServerTypes`  

__v1.15.1__  

- update `api` types  
- update `SocketController` object types  
- add `APIController.ts`  

__v1.15.0__  

- add `api` types  
- add `APIController`, `ChatController`, `SocketController`  
- update `ServerObjects`  

__v1.14.3__  

- move `ServerObjects` types from main server  
- define types of server object maps  

__v1.14.2__  

- add `SplitURL`, `RouteObject`, `AugmentRequest`, `AugmentResponse`, `RoutedResponse`  
- add `DeepVoyage` interfaces and update server  

__v1.14.1__  

- add `ServerEnvironment`, `ServerStats`, `ServerOptions`, `BasicServerGlobal` interfaces  

__v1.14.0__  

- add `utils/web/Cookies`  

[__Changes upto v1.14.0__](./Change-log,-1.0-to-1.14)  