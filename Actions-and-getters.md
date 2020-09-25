In order to use actions and getters we will make use of the mapActions and mapGetters functions. These are set up in a mixin called **storeMappingMixin.js**, which will take an array of getters and an array of actions and will map them to computed properties and methods  respectively. To use these in a page, first you will have to import the mixin
```
import storeMappingMixin from '../mixin/storeMappingMixin'
```
Once you have done that, you will have  to create a mixins section in your export default 
```
  mixins: [storeMappingMixin({
    getters: {   
    }, 
    actions: { 
    }
  })]
```
To add actions or getters, you will have to use the following format
```
property: 'namespace/getter'
```
The first field must the name with which the property or method will be called in the page, while the second will be the entity's namespace, followed by the name of the action or getter you want to import.
For example, let's say that the entity **flows** has a getter named **process**, and that we want to refer to it in the page with the computed property **processes**. The mixin code will then become
```
   mixins: [storeMappingMixin({
    getters: { 
	processes: 'flows/process'  
    }, 
    actions: { 
    }
  })]
```
The same can be done for actions. Once this is set up, actions ad getters can be called as if they were methods and computed properties.
