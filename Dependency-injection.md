
https://www.youtube.com/watch?v=OFPIGlxunL0

![image](https://user-images.githubusercontent.com/40358458/227453177-8771bb28-771a-4170-aa51-59d44b5f729f.png)

We'll look at these 3 scenarios -

1. Code without DI.

![image](https://user-images.githubusercontent.com/40358458/227455076-4e74d2f3-b597-4110-85ec-cafc6a938a8b.png)

Any time a dependency gets changed, the classes need to be fixed again wherever they're used. Hence,
 draw back - code is not flexible, code is not suitable for testing as engines & tires may change wrt time & they may have other dependnecies as well.

2. DI as a design pattern - Coding pattern where in the class recieves its dependencies from external resources rather than creating them itself. 

Difference - without DI vs with DI 

![image](https://user-images.githubusercontent.com/40358458/227456163-cdd64993-3a3e-43cf-8b6f-b91242b34d89.png)

With DI => dependencies moved from inside of the constructor to the parameters of the constructor. **Hence, the car class doesn't really create the dependencies anymore, it just consumes them. **

The creation of such dependencies is external to that class & by doing that both the drawbacks we had are resolved.

The code becomes much more flexible now, even if we make the changes in any dpendencies, the car / tyre class remains intact.

![image](https://user-images.githubusercontent.com/40358458/227457113-88870aaf-419d-4e59-833b-92f85c6fa397.png)

Since, we're in the complete control of our dependencies, we can mock the data to suit our needs. 

When the dependencies have further dependencies, then it becomes difficult to manage them as we've to declare their dependent dependencies too.

![image](https://user-images.githubusercontent.com/40358458/227457904-4192c953-0b86-4dda-ae2e-ab47522599de.png)

This is when the angular's DI as a Framework comes into the picture.

3. DI as a Framework -

It has an injector where you register all your dependencies, it acts like a container for all the dependencies etc. The F/W will manage all the dependencies so that you don't have to keep a track of it. 

![image](https://user-images.githubusercontent.com/40358458/227458731-22fc7823-d490-4e3d-9997-0a526dcd83fd.png)

Steps -

1. Define a service class.
2. Register with an injector.
3. Declare the service class as a dependency in the other classes where it's to be used. 

![image](https://user-images.githubusercontent.com/40358458/227459180-3d4bbd64-a1c3-4a1b-b0b0-8b08d81b26ef.png)











