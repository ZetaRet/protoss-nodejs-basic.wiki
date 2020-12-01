## Change log  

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

__v1.13.5__  

- update module and constructor `d.ts`  

__v1.13.4__  

- add module interface in `d.ts` per server  

__v1.13.3__  

- add `DeepVoyage.ts` server  

__v1.13.2__  

- update `d.ts` utils  

__v1.13.1__  

- update `d.ts` server types  

__v1.13.0__  

- swap `index` and `ProtoSSChe` modules  
- install embodiment of `TypeScript` using `d.ts`  
- auto declare namespace, interfaces and types  

__v1.12.9__  

- add `asynchronous grid` to `XProtoSSChe` base server  
- void `initRoute` methods  

__v1.12.8__  

- update `MD` documentation  
- add `H2` insecure support on module instance through `stats.json`  

__v1.12.7__  

- add `MD` documentation and `.js` per side module  

__v1.12.6__  

- add `querySafe` in `HTMLParser`  
- add `HTMLDomElement` json descriptor  

__v1.12.5__  

- add `query` & `HTMLDomElement` in `HTMLParser`  

__v1.12.4__  

- update `README.md`  
- update flags in `Subserver`  

__v1.12.3__  

- upgrade `index` request events  

__v1.12.2__  

- upgrade proxy router in `Subserver`  

__v1.12.1__  

- optimize source in `index`  
- `promiseConnectTo` in `LobbyServer`  
- current page and index of route object provided in `Subserver`, including proxy page  
- `addRegPathListener` wrapper in `Subserver`  
- `dataJoin` property implemented in `index` & `XProtoSSChe`  

__v1.12.0__  

- `ProtoSSChe` base server implements additional set of methods as properties for `request`, `cookies`, `body`  
- `HTMLParser` escapes slash `-` in `RegExp` of attributes and tags  
- `HTMLParser` tested on `HTML` `XML` `SVG` templates, maps for attribute keys added `whiteList` and `blackList`  
- `HTMLCache` uses `cfgParser` function in `setPages`  

__v1.11.1__  

- upgrade modules of servers  

__v1.11.0__  

- add `EVENTS`, `layerInitRequest`, and emit events to `request/response` of `XProtoSSChe` server  

__v1.10.2__  

- add `exetemplate` method in page configuration, execute during DOM rendering per each found HTML template  
- update `EVENTS` in `HTMLCache`  

__v1.10.1__  

- add `EVENTS` and `EventEmitter` in `HTMLCache`  

__v1.10.0__  

- optimize source of `index`  
- upgrade of `search` method in `HTMLParser`  

__v1.9.0__  

- add `structures` to `HTMLCache`  
- add `template` cache mechanic to `HTMLCache`  
- add `render` and `binders` to page content process  

__v1.8.7__  

- optimize `watchers` mechanic in `HTMLCache` to absorb multiple calls  

__v1.8.6__  

- add `setPages` macro method to `HTMLCache`  

__v1.8.5__  

- add utility methods of watching files in `HTMLCache` and `HTMLParser`  

__v1.8.4__  

- add `FSWatcher` map to `HTMLCache`, use `watchListener` to update `HTMLCache`  

__v1.8.3__  

- add `FSWatcher` to `HTMLParser`, use `watchListener` to update `HTMLCache`  

__v1.8.2__  

- add `EVENTS` constants to all servers, and export to module  

__v1.8.1__  

- add `application` specific requests before rendering `IncomingMessage`  
- enable `https` server to read external json options  

__v1.8.0__  

- add multiple types of `http.ClientRequest` `http.ServerResponse` `http.IncomingMessage` instances across servers for augmentation purposes  

__v1.7.2__  

- add `version` and `license` in `protossdox.json`  

__v1.7.1__  

- `loadFromJSON` in `RequireSupername`  

__v1.7.0__  

- updated descriptors  

__v1.6.5__  

- support of `namespace` in `HTMLParser` format  

__v1.6.4__  

- `HTMLParser` source optimization, `closeTags` directive  

__v1.6.3__  

- `HTMLParser` attribute debugger  

__v1.6.2__  

- `HTMLParser` and `HTMLCache` recache implementation  

__v1.6.1__  

- `XProtoSSChe` support of JSON post body in route object  

__v1.6.0__  

- `HTMLParser` debugger and cursor tracer {row:column:cursor:length}  

__v1.5.9__  

- `utils` source optimization  

__v1.5.8__  

- `RequireSupername` module swapper of `require`  

__v1.5.7__  

- additional `automata` tags and orders in `HTMLParser`  

__v1.5.6__  

- `HTMLCache` source optimization  

__v1.5.5__  

- `HTMLParser` source optimization  

__v1.5.4__  

- `StringLength` nano class added  

__v1.5.3__  

- `HTMLParser` automaton configuration, use with special tags  

__v1.5.2__  

- `HTMLCache` supports `despace` both in `CSS` and `JS`, updated documentation  

__v1.5.1__  

- `HTMLCache` using `HTMLParser` facilitates page/template output  

__v1.5.0__  

- simple `HTMLParser` added in `utils/html`  

__v1.4.3__  

- `descriptors` implement `imports` based on [`ide-protoss`](https://github.com/ZetaRet/ide-protoss) requirements  

__v1.4.2__  

- module servers initiate with *global.SERVERRequireModule*  

__v1.4.1__  

- index prepends *global.ProtoSSCheXServerPath* to external server module path instance  

__v1.4.0__  

- server layer responses in `XProtoSSChe` instances  

__v1.3.6__  

- *global.ProtoSSCheStatsFile* check before default `stats.json` file path  

__v1.3.5__  

- `readRequestBody` in index checks for aborted request and proceeds with empty body  
- `autoCookie` in *XProtoSSChe*  

__v1.3.4__  

- `async` option before `endResponse` of *XProtoSSChe* and event on response  
- `updateCookies` call in *XProtoSSChe.endResponse*  
- updated `example.js` with throttled async response  

__v1.3.3__  

- `getModuleInstance` function added  
- `H2` server enabled per `httpsop` configuration in `stats.json`, only secured servers are allowed  

__v1.3.2__  

- *XProtoSSChe* server augments body to *request*  

__v1.3.1__  

- protected properties and methods in documentation of `index.js`  
- transfer of `https configuration` from `statsout` to `statsin` of `env` object  
- transfer of loaded module and extended server class to `index` module  
- `updateCookies` method added in base server class  
- `example.js` comments  

__v1.3.0__  

- new `CardServer` module added with internal classes  
- documentation extended of `LobbyServer`  

__v1.2.3__  

- `HTTPS` support in base *ProtoSSChe* server  
- external configuration in `stats.json` of https server  
- `request` and `https request` polyfill of `htserv`  

__v1.2.2__  

- *LobbyServer* secure channel `connectTo` parameter, default events and debug on connect  

__v1.2.1__  

- new `LobbyServer` module added with internal classes  
- `Voyage` and `LobbyServer` `stats.json` added in modules  

__v1.2.0__  

- new `Voyage` server added in modules  
- swaps of servers, ports and modules is eloquent  
- pointers to MD documentation  

__v1.1.4__  

- updated `example.js`  
- `Subserver` route optimization and root emit  

__v1.1.3__  

- index `FS` interval functions  
- `Subserver` route augmentation  
- `example.js` added loading `index.js` as module and configuring simple site  

__v1.1.2__  

- `index.js` `module.exports`  
- environment object implemented  
- `Subserver` `rawpath` code map check  

__v1.1.1__  

- server modules and sample `stats.json`  
- module documentation  
- `Subserver` route methods  

__v1.1.0__  

- route object  
- source optimization  