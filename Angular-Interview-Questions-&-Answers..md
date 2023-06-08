https://www.youtube.com/watch?v=qt8bB84PnQs&list=PLp50dWW_m40VPvdJ7ph1CU8xnQkppnSAE&index=1

![image](https://user-images.githubusercontent.com/40358458/233285424-fbd07400-5f0f-40fa-92af-a687aa8b6e92.png)
<Part 1 & Part -2 Foundations>

Q.1 What is Angular?
Ans. Open Source, FE F/W, developed & Miantained by google. Typescript based. Exciting inbuilt features - components, pipes, stylings, services etc. 

2. Current version - depends on the yeare, Every minor release happens in 3 months, major - 6 months. Jun'23 - Angular 16 [latest]. 

3. Features / Building blocks of angular -

![image](https://user-images.githubusercontent.com/40358458/234255365-6541773c-cdab-4d44-8cae-178f61859966.png)

4. Diff b/w angular & angular JS -

![image](https://user-images.githubusercontent.com/40358458/234255828-8ce60c1a-2256-40ef-86bb-0a4efbcb3ed9.png)

![image](https://user-images.githubusercontent.com/40358458/234256080-75b37dcf-cf94-4c32-bf17-53affbf48263.png)

5. Advantages -

Exceptional community support, excellent client server communication, best in creating complex SPAs, follows MVC - clear understanding of separation of styles, html templates, ts logics altogether, supports 2 way data binding - from template to component, & vice versa etc. DI, Change detection, Forms, Restful services, validations etc. 

6. Disadvantages - 

- tough to learn than react, sometimes complexity increases when code grows.

7. Angular Material - UI Library by angular to create stylish modern web apps, and has great documentation to follow along & get started with!

8. Angular CLI -

Command line interface where we can run commands to build & customize our angular project. 

eg- for new project - ng new, new component - ng g c, serve a project - ng s --o --port 5400

9. Typescript - superset of JavaScript built in need to strictly define types of variables etc in the beginning & keep following the rules for that, so that at the runtime, we can avoid type errors & unexpected code results. It saves a lot of time as compared to JS. 

- Microsoft based. Current version - ?

10. Angular universal - Server side rendering module for angular apps in various scenarios. Community driven project ; avl under @angular/platform-server-package. Integrated with angular CLI. 

11. Angular ivy - new rendering engine for angular. From Angular 8, preview version can be opted. 

Doubt - Community project means open source ?? 
Need of Ivy?? And, default angular engine? 

tree shaking? 

12. rendering engine -  

https://www.educative.io/answers/what-is-ivy-in-angular

S/W or program inside a browser; parses & transforms HTML & CSS code so that browser can display it.

![image](https://user-images.githubusercontent.com/40358458/234272662-5636cc5e-033b-4a51-8307-7baf89290550.png)

Angular rendering engine - Need => since, browsers can't render HTML, CSS coming directly from the angular, since they may not be pure as in they're present in the form of components.

![image](https://user-images.githubusercontent.com/40358458/234273494-45e317a9-dda7-4bd7-a130-0421dacae81c.png)

![image](https://user-images.githubusercontent.com/40358458/234273542-a0762652-67bb-4bba-bfdf-07e5dd8dda37.png)

#Benefits of Ivy -

- AOT (Ahead of time) Compilation =>  means compilation of app before it goes to runtime envt. like browser , [pre-compilation] => saves time => Quick. 

- Smaller Bundle size - bundle size = ammt. of code browser downloads to load your app, Ivy downsizes it by tree shaking & AOT. 

- Speed more - SInce, smaller bundle sizes. 

#Before Ivy - previously used engine - "view engine"

Disadvantage of view engine - It had JIT (just in time) compilation => means, Browser downloads the compiler & hence builds the app, Hence - inefficient, slower, burdened.

![image](https://user-images.githubusercontent.com/40358458/234275258-f8cbe1a4-db22-41a1-b385-485a5b3e2283.png)

enableIvy - false - when u don't need it. 
![image](https://user-images.githubusercontent.com/40358458/234275434-49777c8b-1f5a-492a-a16f-43630012aae0.png)
 
13. Bazel tool - massively used build & test tool by Google, keeps track of dependencies b/w diff. packages & build targets. 

![image](https://user-images.githubusercontent.com/40358458/234278716-634d53a8-8039-44e3-8d74-f5332ebd2997.png)

14. Default port - 4200. ng serve --port=500. to change. 

15. Default testing F/Ws - Jasmine = unit tests, Karma = test runner & execution, protractor - E2E test scripts. Every component has spec.ts file - it's written in jasmine, to run we use karma. For E2E, there's a folder in our project directory called e2e folder where in there;s another spec.ts file - that's protractor.

16. package.json => track of all the downloaded packages in the project, details of the project, F/ws used, dependencies, dev dependencies, their versions etc. 

17. Commands to run tests - 
    * ng test = for unit tests
    * ng e2e = for e2e tests.

doubt - Diff b/w running angular testing in jasmine / karma etc vs doing it in the ng serve when the project gets saved & compiled automatically. Need for the testing F/w? 

18. How to update angular apps? => ng update @angular/cli @angular/core

19. Transpiling - during the build, internal conversion of TS code to JS. 

20. CLI version & Angular version + all the dev dependencies & their versions - ng --version. 

21. Linting => process to check whether your code is syntactically correct / code quality , has no errors wrt the typescript. ng lint.

22. window height & width - window object - avl. globally across all the components , no need to inject anything anywhere. use - window.height, window.width. 

23. Where & how do u unsubscribe the observables? 

=> in ngOnDestroy() - use subscription.unsubscribe(). All the unused services / subscriptions shud be destroyed here. 

24. call a method of service directly in template -

serviceName.method();
![image](https://user-images.githubusercontent.com/40358458/234286798-254bbf7b-3afe-44dc-957e-828d940b39d6.png)

https://plainenglish.io/blog/angular-dont-call-a-function-inside-the-template-anymore 

doubt here. 

https://www.reddit.com/r/Angular2/comments/6vvjb6/direct_reference_of_service_instance_in_template/
https://indepth.dev/posts/1299/using-angular-in-the-right-way-template-syntax

25. Disable prefix - ng g c component-name --prefix = false.

26. How to optimize an angular app? 

 * Lazy Loading. * Avoid unnecessary imports * AOT Compilation *remove / avoid  unnecessary 3rd party libraries * App- Bundles, uglified, tree shaking is done.

27. ngZone - Angular dependencies which provides a mechanism, called zones for handling async activities in the browser - setTimeOut, setInterval, promises, changeDetection etc.

![image](https://user-images.githubusercontent.com/40358458/234292986-c53eb674-c64c-4606-a42b-7f3f3d2f0030.png)

Already comes as a part of angular CLI.

<Part- 3 : Modules & components> 

28. Modules - Logical parts / boundaries of our app. eg - users, promotions, dashboard. 1 app -> divided many diff. modules to separate functionality of different features etc. Multiple developers can work accordingly, helps in better code separation.

@NgModule - Decorator that comes up whenever we create diff. modules. 

![image](https://user-images.githubusercontent.com/40358458/234559082-3b907f38-04ac-4a70-8ed7-7f3848079956.png)

It has generally 3 or 4 options - 

![image](https://user-images.githubusercontent.com/40358458/234559617-ff5d5021-df18-426e-b35a-431da61c46b8.png)

- Imports - for other dependent modules. BrowserModule - used in app module, used by default for any web based angular app to run our app in the web.
- Declarations - define components to be loaded in that module.
- bootstrap option - tells angular which component to be loaded first or bootstrapped in the angular app. 
- providers - property /metadata is avl in the @ngModule() decorator & @component() decorator, used to configure the provider. All the services to be used are injected here. 

![image](https://user-images.githubusercontent.com/40358458/234564411-d6c2d4df-5c7e-4be5-9c73-1d368ca4c28c.png)

![image](https://user-images.githubusercontent.com/40358458/234564797-e24cd5b4-918e-482f-962f-cffe14222be2.png)

using providers in @ngModule decorator - will be avl. across all the components of that module.

Merit =>  only 1 instance of that service is created {Singleton }  & will be shared across everywhere.

Demerit => if the service is not in use, then also it'll be loaded. for eg - if we try to incorporate payments service in our e-commerce app, then it won't be used maximum times, as not every user who visits the  website may purchase our products, some may even add to cart & leave or perform diff. actions otherwise. 

Component level - Merit => However, if payments service gets used in payments-component, then better & performance will be improvised, as the user who's making the payment gets to have the instance of the payments service contrary to every other user. 

Demerit => For every component where the service has been declared, new instance will be created even when it's not being utilized. 

Smaller the modules - easier to maintain!

29. default  Bundling manager / module bundler in angular apps. = Webpack [builds the app, compiles & serves to us}

Other tools - Gulp ,Grunt, babel.

30. ngModule - specifies how the application parts are linked to each other, every app - at least 1 ngModule to bootstrap the app, inside app-module. Without ngModule, app not possible, hence we need at least 1 ngmodule.

31. Metadata for ngModule - 
![image](https://user-images.githubusercontent.com/40358458/234581434-9a0f3e5c-82c4-43b4-aedf-e628d429cf70.png)


imports, bootstrap, providers, declarations, exports. 

32. create new module - ng g module <module-name>

33. exporting a component from module makes it available across other modules which might wanna use them.
![image](https://user-images.githubusercontent.com/40358458/234582329-82a29c3f-104b-4050-86da-4525be764de6.png)

34. Adding new module in a module - include in imports array, use => dependency on other modules to be used across within the components.

35. Components - building blocks of angular app, It consists of - html, ts, css, spec.ts everything that u need to start developing your app & even customise it & make it large!

- subset of directives. Unlike directives, each component is linked to only 1 template. In directive, you make a directive & can be used in many templates. 

![image](https://user-images.githubusercontent.com/40358458/234585428-72bfc2f4-4bf4-411f-be02-a35328ad84d1.png)

![image](https://user-images.githubusercontent.com/40358458/234585559-329523c7-2388-42a8-8716-baabaffbcf47.png)

36. Component structure & building blocks - 

- selector => name of HTML to be bounded with the logical component. 
- template or templateURL => inline string / link to external HTML template or view.
- styles - for CSS , can be inline string as well or styleURL - link to external CSS file.
- directives - link to external directive to be used in the component.
- providers - to pass the services. 

   **DOUBT - component - declare service inside provider vs importing & creating an instance in the constructor. **
![image](https://user-images.githubusercontent.com/40358458/235662525-df2b3309-e7fe-463f-a68d-d58feaafe1f0.png)

- template & selector - both need to be single. 

37. Can components be nested? 

yes, 

![image](https://user-images.githubusercontent.com/40358458/235663092-01762224-0c90-4dc2-9690-72107ec082af.png)

38. @Component decorator - constituents of components are defined, created when we create a component using ng g c in angular CLI. 

![image](https://user-images.githubusercontent.com/40358458/235663526-335adfd8-13f4-41cf-b478-287606d2b815.png)

39. Generate new component - ng g c <component-name>

40. Every angular app has atleast 1 component - default - app.component. Without which, no development possible.

41. Angular component lifecycle - 

![image](https://user-images.githubusercontent.com/40358458/235667931-f74ad6f6-19ee-4569-94d1-b22041ed7aa9.png)

1. ngOnInit - called only once. eg - laoded initially ; get response from API to show some data. {Initialization & setting up the input properties}
2. ngOnChanges - called even before ngOnInit. Whenever @Input() object gets changed, called. Simplechanges object -> captures both old & current values of the input values. Gets called often, avoid putting heavy logic here as performance hamper.
3. ngOndestroy - unsubscribe from services , observables. <br> 
4.ngDoCheck - Handles changes that angular can't detect on it's own. Mostly used for => custom change detetction. called everytime whenver detetctChanges() is called using chaneDetetctorRef. Refrain from using both ngOnchanges & ngDocheck() for the same Input as they both may trigger the opertaions being performed on it, as ngOnchanges - called by default & ngDocheck after ngOnchanges {custom detection}.
called after every change detetcion in ngOnChanges & after first time of ngOnInit. Avoid heavy logic here. 
5. ngAfterContentInit - When importing HTML content from outside the component, & inserting it in the current component. Use case - <ng-content> HTML tag & @ContentChild component. Called once after the first ngDocheck. 
6. ngAfterContentChecked - executes after angular cheks the content being projected in the current component. Called after ngAfterContentInit & ngDocheck, Avoid heavy logic. 
7. ngAfterViewInit - called when angular initializes the component's views & subsequent children views. Called once after the first ngAfterContentChecked. First time access to @viewChild is granted from here.
8. ngAfterViewChecked - after initialisation - checking, so called after ngAfterviewInit 7 ngAfterContentchecked.

Snippet when both parent & child are there - 

![image](https://user-images.githubusercontent.com/40358458/235915344-6a7097ac-6f6f-489b-995b-68ef92c80675.png)

Snippet when only child is there - 

![image](https://user-images.githubusercontent.com/40358458/235926183-047c6ba8-c0eb-4712-b853-c23264aee452.png)

When doing change in input variable from child component, ngOnChanges won't get fired up, in turn ngDoCheck() will run as it's more sort of a custom & additional change detection. 

In order to run ngOnChanges, you need to trigger the change from parent component, as the input property is originating from there itself, hence, triggering the change in parent, will cause the ngOnChanges() in child to run. Even when the parent doesn't have any ngOnChanges() method of it's own, yet triggering any change on the input may call ngOnChanges() - default change detection in child. 

![image](https://user-images.githubusercontent.com/40358458/235927900-5f492c7e-e2ca-4155-bef9-8bff4047722b.png)

![image](https://user-images.githubusercontent.com/40358458/235928022-bdc8f77f-6424-4a26-82a1-4d5242b0d0c8.png)


https://smallbatchdevs.com/posts/angular-lifecycle-hooks
https://www.stackchief.com/blog/ngOnChanges%20Example%20%7C%20Angular

42. Diff. b/w constructor & ngOnInit.

Constructor => called first before ngOnInit, comes default with Typescript. The work done in ngOnInit , can be performed here as wel, but angular suggests / or it's preferred to do all angular related bindings in ngOnInit. Here, we can initialize the DI / services but actually what's to be donw with them may be defined in ngOnInit or other methods as per the needs of our app. 

@Input() values aren't accessible in the constructor. 

ngOnInit - Angular F/W lifecycle hook, especially deisgned to do all  the angular related bindings & call / define methods whenever the component gets loaded. 

![image](https://user-images.githubusercontent.com/40358458/235671643-eff7b0fa-729a-4997-b98f-08a5a453aa8d.png)

43. Add condition to ngClass - <p [ngClass]={'show-vertical':isVertical, 'show-horizontal' : !(isVertical)} ; Binds a class / specific style on runtime. 

44. 




















