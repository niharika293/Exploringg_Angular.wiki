In ViewChildren, u can get multiple list of components or DOM elements as an array,  so that they can be manipulated. Unlike view child, which gets only 1 component at a time. 

![image](https://user-images.githubusercontent.com/40358458/236763179-03de9164-0fc1-48b7-9544-be20df61c98b.png)

- gets loaded after ngAfterViewInit()!

- In the app.component, we've called the view-child component twice, yet on using the viewchild only the first matching instance in the DOM is returned.

 ![image](https://user-images.githubusercontent.com/40358458/236766784-d7c82178-35cd-40f2-b569-b7fd41857545.png)

 ![image](https://user-images.githubusercontent.com/40358458/236766866-8e6ac1f7-4ee9-441e-bdce-ac2f102a0ad6.png)

 ![image](https://user-images.githubusercontent.com/40358458/236767001-6d7bcc15-b348-436c-b168-4658e8adf1f8.png)

 ![image](https://user-images.githubusercontent.com/40358458/236767120-7bbcec3a-54ef-405e-a75a-dec8e212e8b1.png)

 ![image](https://user-images.githubusercontent.com/40358458/236767189-60b18b3d-400f-4fad-adfd-2a85885ddaf4.png)

 - Even though, we may see at the browser that the component is getting rendered twice, but in order to manipulate the instances, we still have only one, 
  that's it, we can't deal with multiple instances of it, hence to resolve this problem, we have viewChildren. 
- If you have multiple instances to render, use a viewChildren reference to the component, it'll return a list (array), so u can perform all array based 
  operations / deal with multiple instances as per your need!
 
 ![image](https://user-images.githubusercontent.com/40358458/236768513-fd087010-9346-4de5-a910-879af6e0a651.png)

 ![image](https://user-images.githubusercontent.com/40358458/236768624-9f5c4a77-630d-4d41-bf2f-7c5bb4c11ed4.png)







