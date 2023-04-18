https://offering.solutions/blog/articles/2018/08/17/using-useclass-usefactory-usevalue-useexisting-with-treeshakeable-providers-in-angular/

Dependency providers tell us on how to use a dependency.

According to the angular docs, let's get familiar with the 2 syntaxes -

1. **providers: [Logger] ** => The *Logger* class provides a *Logger* instance. This syntax is basically a shorthand expression, It gets expanded into a *provider* configuration, defined by the "Provider" interface [refer to point 2]. 

2. **[{ provide: Logger, useClass: Logger }]** => This is the expanded  syntax, It is a full provider object.

   - Above is an object literal with 2 properties : 

     1. "provide" - acts as a key to find the dependency value & configuring into the injector.
     2. "provider definition object" - tells the injector how to create the dependency value. It can be one of these - useClass, useExisting, useFactory, 
         useValue.
     
The article is about, "Provider Definition object", so let's explore these one by one -

1. Class providers - "useClass" => Use this, when you want to use an alternative similar service & implementations. 

    ![image](https://user-images.githubusercontent.com/40358458/229126765-164396b4-d9c1-48a4-b696-055692a4f055.png)

    - this can also be used in the context where we have 2 same services, having same methods & one of them may also contain alternative / substitutional 
      approach towards any logic / operation / more enhancement or emulated features / has more improvisation  for eg - <br/>
       Service A - Method - Logger(), prints - "i am logger" <br/> 
       Service B - Method - Better_Logger(), prints - "i am better logger"  <br/> 
       Service C - Method - Even_Better_Logger(), prints - "i am even better logger"  <br/> 

     ![image](https://user-images.githubusercontent.com/40358458/229127960-e72105c3-e294-41c4-8917-a2404d714b10.png)

     This means that whenever the "Logger" dependency is requested, "Even-Better" class would be instantiated instead. 

     Another example - 

     ![image](https://user-images.githubusercontent.com/40358458/229128488-b25b171d-ee1f-4558-9f85-5a4493e9de59.png)

      here, we're using useClass for Test service 2, so now we're telling angular that whenever we're asking for the service Test Service, we want to use 
      a different service instead. _**Quite surprising, isn't it? This is how angular can surprise u in many ways !! **_

2. Alias providers - "useExisting" => 

   ![image](https://user-images.githubusercontent.com/40358458/229131851-e27e8c02-850a-4014-b118-c9be0c5912ed.png)

   
   ![image](https://user-images.githubusercontent.com/40358458/229131955-d0fe11ba-ff5c-42ac-9c2f-e52b49e04858.png)

   ![image](https://user-images.githubusercontent.com/40358458/229132086-036523f0-b372-40dc-b518-ad1e72cded62.png)

   doubt here - https://stackoverflow.com/questions/38420933/angular-2-useexisting-providers

   http://www.sahosofttutorials.com/Course/Angular7/142/

   Here, in this eg - useClass would also do the same, then what's the purpose for useExisting. ??

   
  ![image](https://user-images.githubusercontent.com/40358458/232698615-9e75093c-8996-45ff-bc58-b17a92546f6c.png)

  Here, useExisting would only use the existing instance of the provider, instead of creating a new one! That's the huge diff b/w **useClass & 
  useExisting.**










 