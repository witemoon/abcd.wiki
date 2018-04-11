# Equipment Array

### sample equipment obj 
{"Equipment":"XXXXXX-5","Business Address":"XXXXXXX-5","Business Contact":"XXXXXXX-5","Lease":"XXXXXX-5","Lease Status":"XXXXXX-5","Make and Model":"XXXXXX-5","Serial Number":"XXXXXX-5","Equipment Status":"XXXXXX-5"}

### Function

function addNumberOnObject(obj,num){
let obj2 = {}
for(key in obj){
obj2[key] = obj[key]+'-'+num;
}
return obj2;
}

