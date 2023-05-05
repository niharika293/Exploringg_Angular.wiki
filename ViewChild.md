viewChild 

 - To inject a reference to existing component or DOM Element. 
 - gets loaded / initialized only after ngAfterViewInit();

 
 ![image](https://user-images.githubusercontent.com/40358458/236441464-54946d10-fc07-4492-b009-038a1a9641f5.png)

 - 1. For Referencing a DOM element - Add a template reference variable to the HTML tag. 
 
 ![image](https://user-images.githubusercontent.com/40358458/236444666-d0c1468c-b165-4b8c-9162-079f7f6a3bcc.png)

 - use the template reference variable in the component.
  
  ![image](https://user-images.githubusercontent.com/40358458/236444892-1fe8d20c-c9ef-4a22-8340-20bc8a8f5121.png)

  
   ![image](https://user-images.githubusercontent.com/40358458/236445009-4fc015cf-e19f-4ee8-8af6-11904e0e38eb.png)

 - 2. For manipulating / updating any child component. 

 Steps -
  - 1. Create a child component. 
    
   ![image](https://user-images.githubusercontent.com/40358458/236471547-99a89fee-dca1-43f1-9271-44a8ec7f0668.png)

 - 2. Reference it in the component. 
  
  ![image](https://user-images.githubusercontent.com/40358458/236472455-bd667162-fd5f-42b1-a998-30aee51844de.png)

 - 3. In View-child component, we can initialize a variable to false, and we can edit it there also. But, when the parent component edits it & changes 
  it's value then the old value will be over-ridden. 

 - Even, if we set the value in child's ngAfterViewInit, we may think that child will render later so parent won't have the authority to overpower the 
  child. But, that's wrong,. because according to the angular lifecycle hooks, after the parent's ngOnInit -> Child {ngOnInit + ngAfterViwInit} -> Parent 
  {ngAfterViewInit}. hence, parent has the power to set / update the child's properties. 

 - child component may set the variable in ngAfterViewInit - 
  
  ![image](https://user-images.githubusercontent.com/40358458/236474828-d243884e-ecb4-4bdc-8f87-cd8509565f67.png)

- parent overriding the child - 

  ![image](https://user-images.githubusercontent.com/40358458/236475110-7b6faad3-a0b7-4d75-9bd5-ebc0bb55136e.png)

- hence, DOn't underestimate the power of ViewChild!
  ![image](https://user-images.githubusercontent.com/40358458/236475267-09ac4f83-41bc-45fa-8811-6d4c5b1261a5.png)







 
 

 