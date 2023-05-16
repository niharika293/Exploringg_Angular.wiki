- Process run by angular in order to check whether the app's state has been changed. Happens from top to bottom. It runs periodically so that changes in the logic / components / data models are getting reflected in the view. {also happens on data binding - component to view / view to component} 
- triggered manually on some event or asynchronously also (API calls or async events in DOM etc).  more examples -{mouse move, HTTp call, setInterval  promise}. Also angular monitors after every few ms if there has any change happened. 
- Change Detection -> highly optimized, performant but can cause issues if being run too much.  
- Motive => to render fresh and the latest content on the screen. 
- *Immutability* => If any change is done on an object or array, for eg. adding / removing item from the array, then you need to create a new instance of that array or object. After some time, the old instances will be removed by the garbage collector from the memory. Whenever immutability is performed, we're sure that memory wastage / leaks are not happening as the Garbage collector keeps on removing the unused / unnecessary chunks of pieces from the memory. 

https://angular-training-guide.rangle.io/immutable

IT means something can't be modified after being instantiated, if needed then create it with the new value instead!

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/9e6948da-4c3b-4253-8f2e-6a177a7fb21e)

here, newAge has been initialized with emp,age, after instantiating, if we update emp.age, then newAge will still have the old value. because, Age is a number & numbers are immutable. if, however i want to see a change here, then i must do that by re-creating with new value again. 

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/0d1ae6b0-370d-45ed-bb4e-2d4dd645f387)

Now, we can see that age is updated, reason is that we instantiated an object this time, instead of the number. Since, objects are mutable so we can change their properties by recreating them with the new value.

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/7fa02d90-f2f7-4a19-9b8e-7479302254c4)

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/453d280e-36f6-4e92-826f-3a1207fec8b2)


- Strategies for change detection => default, onPush.

- Default Strategy - Since, Angular app is represented via component tree, so whenever changes are made in any component the default change detetction happens for each & every component that is present in the component tree.

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/1528a7dc-79a8-4dcb-a657-dbfc98c2e23f)

If we fire an event in the last level forgotPassword component then change detection will be called out for every component too. Flow - top to bottom => unidirectional always. 

Every component is checked on the basis of the updation of the data model in this case, if yes, then angular re-renders the view.

Benefits => Unidirectional approach makes sure that the view can't be updated once it's composed. So, inconsistencies with the app are avoided. In order to update the view, the whole change detection needs to be run again, with this approach.

Drawbacks => Time consuming, if your app is quite large then having too many components will be checked in the hierarchy again & again , hence the performance of the app is impacted. 

-onPush Strategy - emphasize on *Immutability* ; means wherever it's used in whichever components, those components will be checked only on certain basis i.e. when the object reference gets changed instead of the changes in data only ; & hence we can avoid change detection everytime. The app's performance can also be boosted accordingly. 

Usage - Declare in the @Component selector =>  changeDetetction - changeDetetctionStrategy.OnPush !

In onPush, change detetction will only happen under the following circumstances -

1. Change in input reference

- In default strategy, the change detection always runs whenever there's a change in the @Input element, but with onPush, the change detection runs only when there's a change in the reference of the Input object , i.e when immutability is properly followed. 

- Avoid array.push() methods here, as the onPush Change detection won't detect any changes. instead use spread operators to create a new reference of the array. 

2. Event from component or one of it's children.

- With onPush, every time an event is fired from a component or it's child, change detection will always run for all the components in the component tree. 

- But, in the case of following scenarios, change detection won't be run -
 - setTimeout, setInterval, promises, any subscription made to the observable.
3. Async pipe from the template - emitting new value.

- The async pipe internally calls markForCheck() which is responsible for the change detection triggers.

4. Manual change detection. 

- When to use manual change detection? => When u use onPush Strategy & you don't want to follow immutability & keep wanting to mutate your data, then comes in the picture - "MANUAL CHANGE DETECTION"! 

- For example - you may not want to use spread operators, or u still want to have observables in your code. But OnPush strategy won't detect any changes here, right? So, what you can do is to just invoke manual change detection. 

- Ways to detect manual change detection -
 - detetctChanges() => Create an instance of the changedetetctorRef in your constructor & call detetctChanges(). This will invoke change detection on it's views & children. 

 - ApplicationRef.tick() => triggers change detection for every component in the component tree. 

 - markForCheck() => marks all onPush ancestors to be checked once, either on the current or next change detection cycle. 

Example -


![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/d8443950-02c7-4284-90e0-ab0f5ec2b108)

here, add action event is being fired up from parent component to child, and since this is default change detection, so we'll be able to see new actions getting added up in the list. 

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/59d4828c-db7f-454e-b46e-abb7d885f561)

Now, let's change the change detection strategy to On push in the child component. 

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/2e657543-69f0-4398-bed2-89b4552b1c17)

Upon firing the same event from the parent, still the child's view not getting rendered with the new action.

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/d9140daa-82dd-48e4-8889-d42e99ca85a8)

Even though, on the console we can see that the list is getting updated with the new action. 

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/79ec3ac1-66c7-4436-ac2a-a4e87e64bd74)

Reason is we're using .push() method to mutate the data & not changing the reference of the input object, We're not following immutability. 

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/4ba58792-7f1b-4623-98e0-b8c281736104)

Now, the changes are visible, because we've followed immutability!

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/4aa96879-8d1a-440a-bfc0-e21dcec577e8)

If we don't want to use the immutability, then we can run the ChangeDetectorRef to detect the changes. 

So, on child component, inside the ngDoCheck(), we've detected the changes and it works fine!

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/e4b31632-8ec6-4531-894a-e36cb571d921)

Why ngDoCheck()? => Since it gets called up even after the default change detection has finished it's cycle. t's sort of an advanced & custom change detection!

![image](https://github.com/niharika293/Exploringg_Angular/assets/40358458/e1f8b1cc-1f10-4208-933e-d1771f7d8462)

Now, the actions are visible enough !






 











