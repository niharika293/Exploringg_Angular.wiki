- Process run by angular in order to check whether the app's state has been changed. Happens from top to bottom. It runs periodically so that changes in the logic / components / data models are getting reflected in the view. 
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









