https://offering.solutions/blog/articles/2018/08/17/using-useclass-usefactory-usevalue-useexisting-with-treeshakeable-providers-in-angular/

Dependency providers tell us on how to use a dependency.

According to the angular docs, let's get familiar with the 2 syntaxes -

1. **providers: [Logger] ** => The *Logger* class provides a *Logger* instance. This syntax is basically a shorthand expression, It gets expanded into a *provider* configuration, defined by the "Provider" interface [refer to point 2]. 

2. **[{ provide: Logger, useClass: Logger }]** => This is the expanded  syntax, It is a full provider object.
 