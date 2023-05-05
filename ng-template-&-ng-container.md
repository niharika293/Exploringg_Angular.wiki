ng-container 

 - Since, we can't use more than 1 template bindings on an element, example - <div *ngIf="something" *ngFor="iterable-statement"> ; not possible, hence we need to use another div. Problem with addiitonal divs => They're rendered on DOM always. So, ng-container is the alternative, where we can use it as a parent to have our bindings. 

![image](https://user-images.githubusercontent.com/40358458/236436396-5860f529-cef0-4528-9fa1-8daabc5fa8d9.png)

ng-template =>

- It doesn't get rendered by default, visible only when used with structural directives eg. *ngIf, ngFor, ngSwitch etc. 
Only the content gets rendered on the page, which is not surrounded with any of the div / span tags. 

![image](https://user-images.githubusercontent.com/40358458/236437676-24ccf549-ba03-46a4-be4a-d06aba87fed0.png)

Without any directive, ng-template won't render any content. It won't be there at all in the DOM. 

![image](https://user-images.githubusercontent.com/40358458/236439381-36cd5a49-83e6-4010-ac51-55f3f53839f4.png)


Without ng-container, we may choose to wrap our block of container code in multiple divs, based upon certain ngIF conditions, but when they;re rendered they may put a lot of load on DOM. 

![image](https://user-images.githubusercontent.com/40358458/236438045-c2468e25-2f46-4f8e-833e-8c1e72f47180.png)

![image](https://user-images.githubusercontent.com/40358458/236438321-0b8d871a-792b-4971-938f-8a23c7d99002.png)

So, use ng-container instead of div, the data will still be displayed but not in div & DOM will be less overloaded making your web apps run faster!



