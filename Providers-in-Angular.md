Provider - Instruction to the DI system on how to obtain a value from the dependency.

https://angular.io/guide/providers

![image](https://user-images.githubusercontent.com/40358458/227916350-357fd21e-c44d-46ba-adbd-2a25a18a47e9.png)

![image](https://user-images.githubusercontent.com/40358458/227916417-8398f3bd-d4eb-4bdd-982f-c1e314f10b91.png)

This was bout limiting the provider scope to the modules. 

Although limitations can also be done at the component level -

Doing that makes the service available to that component & its descendants, no other components of the module can use it.

![image](https://user-images.githubusercontent.com/40358458/227917863-cacd9047-0ba0-4fb1-8928-a0618d41c58f.png)

![image](https://user-images.githubusercontent.com/40358458/227918101-3ed7e392-b291-43f0-9dd0-bef8e3580220.png)

Services are singleton, within the scope on an injector => means that if a service is to be used eg. in users module then at most one instance of it, will be created at that time & used. More than 1 not possible.

![image](https://user-images.githubusercontent.com/40358458/227919010-636c5558-b12e-4640-ad92-7972f6834afc.png)


