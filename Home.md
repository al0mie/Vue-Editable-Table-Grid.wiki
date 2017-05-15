Required params for vue-editable-grid

`fields` - list of fields the table. Where you need to set
`Title` - name of the column
`Name`  - name in the resource Example:
```js 
fields: [
    {
        title: 'Username',
        name: 'username'
    },
    {
        title: 'Email',
        name: 'email'
    },
    {
        title: 'First name',
        name: 'first_name'
    },
    {
        title: 'Last name',
        name: 'last_name'
    },
    {
        title: 'address',
        name: 'address'
    }
]
```
or

```js
fields: [
  'username', 'email' ,'first_name', 'last_name', 'address'
]
```

`apiUrl` - url resource for loading data

Full example [here](https://github.com/al0mie/Vue-Editable-Table-Grid/blob/master/resources/assets/js/components/Example.vue)



