## Change log  

__v3.6.2__  

- `DataValidator` implement array and data null types, resolve additional try catch cases  

__v3.6.1__  

- `DataValidator` update of d.ts and null types, resolve of try catch case  

__v3.6.0__  

- `HTMLCache` despace variation  
- declare module of `ChatController` for augmentation  
- change web socket example to extend api `ChatController`  
- update types  

__v3.5.0__  

- `DataValidator` error implementation and reset  
- update api example with error validation test  
- update types of `HTMLCache`  

__v3.4.1__  

- change watchers in `HTMLCache` to use watch id for many watchers of the same file  

__v3.4.0__  

- `HTMLCache` auto __version__ attribute for css and js files, watch for changes  
- add in `ListDir` __nocache__ per file  
- add in `ListDir` __hashMap__ caching by prefix for all files (i.e. prefix.[name].[contenthash].js) to construct new main fileid without versioning hash in its name  
- `ListDir` access now supports star * to check all files  
- update examples (fileload, htmlserverload) and `d.ts`  

__v3.3.0__  

- access map per file id and authorization handler in `ListDir`  
- service files based on permissions including frontend dynamic imports as lazy loading, use of cookie header only with domain path set to root and user session of cookie plus tokens  
- update in fileload example about ListDir access handling  
- chat example changed to use the api socket controller  

__v3.2.0__  

- add proxy examples in `api_example.js`  
- add main file const export  
- add `emitStars` to `Subserver` and change proxy to be under `emitExacts` terms  
- fixes in web socket example  
- add `SocketController` and `ChatController` to filebase  

__v3.1.5__  

- changes in the star route algorithm of `Subserver`  

__v3.1.4__

- fix in `LobbyServer` request method  

__v3.1.3__  

- add process termination signals to global error handling  
- add disable stats write file global boolean  

__v3.1.2__  

- no collectionMax by default  
- add more stats in `XProtoSSChe` async monitoring  

__v3.1.1__  

- zero collectionMax to evade collectionRR  
- add process events and global listeners  

__v3.1.0__  

- add timestamps to request and response  
- add collection of requests and responses  
- create async stats view of the system in comparison to server usage based on collection  

__v3.0.6__  

- add .ts of `LobbyServer`, `CardServer`  
- recompile modules  

__v3.0.5__  

- add .ts of `XProtoSSChe`, `Subserver`, `Voyage`  

__v3.0.4__  

- add .ts of `index`, `ProtoSSChe`  
- recompile  

__v3.0.3__  

- add .ts of `HTMLCache`, `HTMLParser`, `HTMLDomElement`, `ObfuscateCSSHelper`, `ReplaceHTMLParams`  
- recompile  

__v3.0.2__  

- add .ts of `RequireSupername`, `CookieHelper`, `ListDir`, `Logging`, `Multipart`  
- recompile  

__v3.0.1__  

- add .ts of `StringRef`, `NumberRef`, `BooleanRef`  
- fix tsc options  
- recompile  

__v3.0.0__  

- create `src` and `dist` folders  
- updated classes, types, examples  
- change file and namespace to load from `dist`  
- enable use type __module__ in `tsconfig.json` upto __ES2022__ for projects  
- add new .ts files  

__v2.18.0__  

- add global exceptions and errors to `d.ts`  
- add `websocket` example  

__v2.17.0__  

- add `Logging` in formats: txt, md  
- update __api_example__  

__v2.16.0__  

- add `d.ts` of new files  
- update examples  

__v2.15.4__  

- move `Multipart.js` to __utils.web__  
- update __file_example__  

__v2.15.3__  

- create `ObfuscateCSSHelper` and `ReplaceHTMLParams` in __utils.html__  
- create `CookieHelper` in __utils.web__  
- replace examples with new helper utils  

__v2.15.2__  

- update `HTMLCache` to work with many space separated js node exe methods  
- add to __htmlserverload__ obfuscator of html/css with js as an example  
- style __html__ using random generated class and replace previous on reload  

__v2.15.1__  

- optimize `execDom` in `exePage`  
- clear context using `HTMLParser` and `HTMLCache` recache  
- add node exe methods to swap content, preserve on modification  
- test timestamp output of server exported json var  

__v2.15.0__  

- add global exception and error filter plus boolean  

__v2.14.3__  

- update `Cookies` and __apiprovider__ example  

__v2.14.2__  

- `HTMLCache` preference of __base__ or __prefix__, config in `ListDir`  
- add `HTMLParser` decorator and __exe__ functionality per dom element  
- update example: __htmlserverload__  

__v2.14.1__  

- update `HTMLCache` to use `ListDir` browser loading of __style__ and __script__  
- start type module environment  
- add global `require`  
- update examples: __fileload__, __htmlserverload__  

__v2.14.0__  

- update `declare module` to d.ts  
- add `keepAliveTimeout` and `headersTimeout` to server stats and init set in seconds  
- update snippets for javascript/typescript  

__v2.13.4__  

- add `declare module` to d.ts  
- more snippets plus typescript  
- update api example to test APISnippetExample, also in vscode_snippets (Router Data Service + CRUD APIController)  

__v2.13.3__  

- add `ProtoSSCheRequire` global method to use instead of `require`  
- support of type:module in package.json  
- add declare module string path, use node_modules symbolic links automation of folders in case of import  

__v2.13.2__  

- add vscode snippets  
- add node binary `Randomizer` with seeding to api and d.ts  
- touch destructering require  

__v2.13.1__  

- add `stock` example  

__v2.13.0__  

- add `CharMap` with unicode alphabets  

__v2.12.0__  

- add `DataValidator` and d.ts  
- update `api_example.js` to test validation of input  

__v2.11.0__  

- update of `README.md`  
- update of d.ts  

__v2.10.0__  

- add `ListDir` to web utils and d.ts  
- modify `file_example.js` to service per `ListDir` configuration  

__v2.9.0__  

- add `.prettierrc.json`  
- add scripts to `package.json`  
- run prettier reformat  

__v2.8.0__  

- `__disablePipeline` of response stops the pipeline of `endResponse`  
- string merger of `__data` executes on non zero length  
- `headersSent` of response prevents `writeHead` in `endResponse`  
- `RequestHeaders` and `ResponseHeaders` in d.ts to augment incoming request headers  
- `REQUEST_URL` and `REQUEST_METHOD` override url/method of request  

__v2.7.0__  

- move example.js to examples/basic/  
- `LobbyServer` uses string or buffer in `onConnected`  
- debugRouteList in `Subserver`  

__v2.6.0__  

- use `__await` Promise parameter of response for preconditional balking in `endResponse`  
- prevent * in page path for input in `routeCallback`  

__v2.5.0__  

- `endResponse` in `XProtoSSChe` server converts Object and Array to json  
- update `apiprovider` example to test return of Promise object as json  
- `removePathListener` also with * path  
- prototypes to response object: `__asyncEnd`, `__asyncDataEnd`, `__asyncJsonEnd`  

__v2.4.0__  

- add `Router` to api and d.ts  
- `addRouter` method in `Subserver`  
- new d.ts in `ServerObjects` for `SingleServerStats`, `ClusterStats`  
- update `apiprovider` example to test `Router`  
- listen for * path in `addRegExpPathListener`  

__v2.3.0__  

- add `BooleanRef`, `NumberRef`, `StringRef` to nano utils  
- `swapBodyBuffer` in env  
- move `splitUrl` before request middleware  

__v2.2.0__  

- add `__breakRoute` after middleware  
- callback array or function in `addParamsPathListener`  
- export `getNodeServer` in main server module from `getModuleInstance`  

__v2.1.0__  

- move Premise implementation from `indexPremiseTS` to `api/PremiseData`  
- fileless startup support  
- #ENUM map per name of modules loads server  
- add new globals  
- compile .js of .ts files  

__v2.0.2__  

- move body in midobj of Subserver middleware  
- add `__json(data, code?)` to response prototype  

__v2.0.1__  

- add `package.json`  
- add const transportation object in middleware  
- add headers to const object of response middleware  

__v2.0.0__  

- add `pathEmitter` separation of event logic in `Subserver`  
- add additional meta data in protossdox.json  
- add request and response middleware processing  
- json content type converts non-String objects using .toString()  

[__Changes upto v2.0.0__](./Change-log,-1.15-to-2.0)  