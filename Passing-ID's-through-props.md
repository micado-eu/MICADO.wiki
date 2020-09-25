In order to pass ID's through props, we will have to first update the routes. So, go to the router and add a new route, like the following
```
{ path: '/page/:id', name: 'pathname', component: () => import('pages/Page.vue'), props: (route) => ({ ...route.params })  },
```
This tells the router where to go and which page to load, and also that we want to send a prop through it. Said prop will then be usable in the page and will also appear in the page url.
In order to make use of the prop in the desired page, we will first have to "send" it. This can be done by creating a method associated to a click event on the starting page, with the following code inside
```
this.$router.push({ name: 'pathname', params: { entity_id: this.entity.id } })
```
where `pathname` is the name we choose in the routes, the first field of params is the name of the prop we want to send and the second field is the value associated to it. So, this will route us to the landing page and will pass a parameter called `entity_id`.

On the landing page, there must be a props field in the export default
```
props: ["entity_id"]
```
Now the prop can be used freely in the page. In order to avoid errors when refreshing the page, we will only send ID's via props and not a full object. 
Let's say we want to edit a specified process. First, we will send the ID via props as described above; then we will use the ID to filter through the process list and only pick the one with said ID; finally we will assign the result to a local object so we can modify it.