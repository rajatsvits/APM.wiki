1. We could create component classes and templates manually or we can use angular CLI to do it.
2. Use angular command to create {image}
3. Use safe navigation to prevent undefined errors as HTTP is asynchronous and may not have fetched the data. 
4. safe navigation simply returns null and doesn't create an undefined error.
5. It's not the best option as it doesn't work with NgModule two-way binding and it could also be tedious when displaying many properties. **images
6. We use ngIf to check whether the property exists. 
