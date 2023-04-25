https://www.youtube.com/watch?v=qt8bB84PnQs&list=PLp50dWW_m40VPvdJ7ph1CU8xnQkppnSAE&index=1

![image](https://user-images.githubusercontent.com/40358458/233285424-fbd07400-5f0f-40fa-92af-a687aa8b6e92.png)

Q.1 What is Angular?
Ans. Open Source, FE F/W, developed & Miantained by google. Typescript based. Exciting inbuilt features - components, pipes, stylings, services etc. 

2. Current version - depends on the yeare, Every kinor release happens in 3 months, major - 6 months.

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
 










