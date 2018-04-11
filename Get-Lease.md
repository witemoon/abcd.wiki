# Equipment Array

### sample equipment obj 

```
{"Equipment":"XXXXXX-5","Business Address":"XXXXXXX-5","Business Contact":"XXXXXXX-5","Lease":"XXXXXX-5","Lease Status":"XXXXXX-5","Make and Model":"XXXXXX-5","Serial Number":"XXXXXX-5","Equipment Status":"XXXXXX-5"}
```

### Function

```
function addNumberOnObject(obj,num){
let obj2 = {}
for(key in obj){
obj2[key] = obj[key]+'-'+num;
}
return obj2;
}
```

### Result

```
[{"Equipment":"XXXXXX-0","Business Address":"XXXXXXX-0","Business Contact":"XXXXXXX-0","Lease":"XXXXXX-0","Lease Status":"XXXXXX-0","Make and Model":"XXXXXX-0","Serial Number":"XXXXXX-0","Equipment Status":"XXXXXX-0"},{"Equipment":"XXXXXX-1","Business Address":"XXXXXXX-1","Business Contact":"XXXXXXX-1","Lease":"XXXXXX-1","Lease Status":"XXXXXX-1","Make and Model":"XXXXXX-1","Serial Number":"XXXXXX-1","Equipment Status":"XXXXXX-1"},{"Equipment":"XXXXXX-2","Business Address":"XXXXXXX-2","Business Contact":"XXXXXXX-2","Lease":"XXXXXX-2","Lease Status":"XXXXXX-2","Make and Model":"XXXXXX-2","Serial Number":"XXXXXX-2","Equipment Status":"XXXXXX-2"},{"Equipment":"XXXXXX-3","Business Address":"XXXXXXX-3","Business Contact":"XXXXXXX-3","Lease":"XXXXXX-3","Lease Status":"XXXXXX-3","Make and Model":"XXXXXX-3","Serial Number":"XXXXXX-3","Equipment Status":"XXXXXX-3"},{"Equipment":"XXXXXX-4","Business Address":"XXXXXXX-4","Business Contact":"XXXXXXX-4","Lease":"XXXXXX-4","Lease Status":"XXXXXX-4","Make and Model":"XXXXXX-4","Serial Number":"XXXXXX-4","Equipment Status":"XXXXXX-4"},{"Equipment":"XXXXXX-5","Business Address":"XXXXXXX-5","Business Contact":"XXXXXXX-5","Lease":"XXXXXX-5","Lease Status":"XXXXXX-5","Make and Model":"XXXXXX-5","Serial Number":"XXXXXX-5","Equipment Status":"XXXXXX-5"},{"Equipment":"XXXXXX-6","Business Address":"XXXXXXX-6","Business Contact":"XXXXXXX-6","Lease":"XXXXXX-6","Lease Status":"XXXXXX-6","Make and Model":"XXXXXX-6","Serial Number":"XXXXXX-6","Equipment Status":"XXXXXX-6"},{"Equipment":"XXXXXX-7","Business Address":"XXXXXXX-7","Business Contact":"XXXXXXX-7","Lease":"XXXXXX-7","Lease Status":"XXXXXX-7","Make and Model":"XXXXXX-7","Serial Number":"XXXXXX-7","Equipment Status":"XXXXXX-7"},{"Equipment":"XXXXXX-8","Business Address":"XXXXXXX-8","Business Contact":"XXXXXXX-8","Lease":"XXXXXX-8","Lease Status":"XXXXXX-8","Make and Model":"XXXXXX-8","Serial Number":"XXXXXX-8","Equipment Status":"XXXXXX-8"},{"Equipment":"XXXXXX-9","Business Address":"XXXXXXX-9","Business Contact":"XXXXXXX-9","Lease":"XXXXXX-9","Lease Status":"XXXXXX-9","Make and Model":"XXXXXX-9","Serial Number":"XXXXXX-9","Equipment Status":"XXXXXX-9"},{"Equipment":"XXXXXX-10","Business Address":"XXXXXXX-10","Business Contact":"XXXXXXX-10","Lease":"XXXXXX-10","Lease Status":"XXXXXX-10","Make and Model":"XXXXXX-10","Serial Number":"XXXXXX-10","Equipment Status":"XXXXXX-10"},{"Equipment":"XXXXXX-11","Business Address":"XXXXXXX-11","Business Contact":"XXXXXXX-11","Lease":"XXXXXX-11","Lease Status":"XXXXXX-11","Make and Model":"XXXXXX-11","Serial Number":"XXXXXX-11","Equipment Status":"XXXXXX-11"},{"Equipment":"XXXXXX-12","Business Address":"XXXXXXX-12","Business Contact":"XXXXXXX-12","Lease":"XXXXXX-12","Lease Status":"XXXXXX-12","Make and Model":"XXXXXX-12","Serial Number":"XXXXXX-12","Equipment Status":"XXXXXX-12"},{"Equipment":"XXXXXX-13","Business Address":"XXXXXXX-13","Business Contact":"XXXXXXX-13","Lease":"XXXXXX-13","Lease Status":"XXXXXX-13","Make and Model":"XXXXXX-13","Serial Number":"XXXXXX-13","Equipment Status":"XXXXXX-13"},{"Equipment":"XXXXXX-14","Business Address":"XXXXXXX-14","Business Contact":"XXXXXXX-14","Lease":"XXXXXX-14","Lease Status":"XXXXXX-14","Make and Model":"XXXXXX-14","Serial Number":"XXXXXX-14","Equipment Status":"XXXXXX-14"}]
```