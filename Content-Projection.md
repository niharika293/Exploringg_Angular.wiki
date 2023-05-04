
Content projection - It is a pattern in which We may require to send / insert / project  data dynamically to our angular components. 
 - Is done using Ng-Content. 
 - For Reusable / Scalable components 

![image](https://user-images.githubusercontent.com/40358458/236184553-7717d60d-c568-4659-8cc5-55fa041bd513.png)

Slot can be thought of as a container or div. Multislot => Multiple sets of data. Conditional slot => Based on certain conditions , data will be rendered. 

Content (Data) is sent from one component to another, doesn't mean parent-child relationship always, content can be shared otherwise too!

If, ng-content is removed then the content won't be projected no matter what u send from the calling component. 

![image](https://user-images.githubusercontent.com/40358458/236189422-fce71e1f-a8ef-403e-bd6d-a9c677dfb6ea.png)

![image](https://user-images.githubusercontent.com/40358458/236189477-4baed21e-b12b-47cf-a377-6be3ffd6c104.png)

If there is no select attribute mentioned then, default content would be projected otherwise selectors would be matched for multiple containers / content to be rendered accordingly. 

In the inspector, you can see the ngContent and the selector being rendered.  

![image](https://user-images.githubusercontent.com/40358458/236190179-ff0bccd8-6699-4f7b-8cb5-e2bd1e166218.png)


