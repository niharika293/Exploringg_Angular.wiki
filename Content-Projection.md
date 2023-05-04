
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


Conditional slot - 

1. app-component - We define our content in the ng-template to be projected in the content-projection component. 

![image](https://user-images.githubusercontent.com/40358458/236194854-b99474f2-e63c-4ec9-8d5c-b6da51f569ac.png)

2. capture the projected content in the content-projection component. 

![image](https://user-images.githubusercontent.com/40358458/236195107-f13829a0-b4b2-4906-a93f-a2b6a447be99.png)

3. Display the projected content in the view. ngIf can be removed but is used only to represent the conditional flow. 

![image](https://user-images.githubusercontent.com/40358458/236195218-2c2377c3-69e3-490d-af4c-12a60d1d3637.png)



